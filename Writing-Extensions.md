# Writing Extensions (C++)

An **extension** is a separate Metamod plugin in C++ that adds functions to Lua as `xmod.<namespace>.<function>(…)`, without touching
xmod's core. `xmod_query`, Codex, ModCreator and xbots are extensions. Use one when Lua is not enough: blocking I/O, heavy computation,
third-party libraries, engine/game internals.

Template: `extensions/xmod_hello/` (every feature, tested). Big real example: `extensions/xmod_query/`. API header: `include/xmod_ext.h`;
glue: `include/xmod_ext_glue.h`.

## The model in 6 rules

1. An extension is an ordinary Metamod plugin (`xmod_<name>_mm_i386.so` / `xmod_<name>_mm.dll`), loaded **after** xmod. It connects with
   `xmod_ext_connect()` and registers functions — `xmod_ext_glue.h` does all of that for you.
2. **Sync function** (`register_func`): runs on the game thread when Lua calls it. Must return fast. Never block (no sockets, SQL, big files, sleeping).
3. **Async function** (`register_async`): runs on a **worker thread** and may block as long as it needs. Lua passes a callback as the **last**
   argument; xmod calls `callback(err, result)` later on the game thread.
4. In a worker you may only call `job_*`, `val_*`, `post_main`, `emit_event`, `log`, `log_error`, `color_chat`, `client_print`, `is_main_thread`.
   **Never** touch the engine (`g_engfuncs`, messages, entities, cvars) or Lua from a worker. Need the engine after blocking work?
   `post_main(fn, user)` runs `fn` on the game thread at the next frame.
5. Data crosses the boundary as **value trees** (`XmodValue`): nil, bool, int (64-bit), number, string (binary-safe), array, map. A Lua array
   table becomes an array; any other table a map with string keys. No functions / userdata.
6. Handles (database, socket, file…) are **integers** you give to Lua. Register functions that use a handle with
   `strand_arg = <1-based position of the handle>`: xmod then runs all jobs with the same handle **one at a time, in call order**.

## A complete minimal extension

`extensions/xmod_demo/demo.cpp`
```cpp
#define XMOD_EXT_NAME    "xmod_demo"      // must be unique
#define XMOD_EXT_VERSION "1.0"
#include "xmod_ext_glue.h"                // Metamod entry points + g_xmod (the API) + g_xext (your handle)
#include <string>

// sync:  xmod.demo.add(a, b) -> number            (game thread, must be fast)
static void f_add(XmodCall *c, void *) {
    if (g_xmod->call_argc(c) < 2) { g_xmod->call_error(c, "usage: xmod.demo.add(a, b)"); return; }   // raises a Lua error
    double a = g_xmod->val_get_num(g_xmod->call_arg(c, 0), 0), b = g_xmod->val_get_num(g_xmod->call_arg(c, 1), 0);
    g_xmod->call_return(c, g_xmod->val_num(a + b));
}

// async: xmod.demo.slow_upper(text, function(err, res) end)   (worker thread, may block)
static void j_slow_upper(XmodJob *j, void *) {
    size_t n = 0; const char *s = g_xmod->val_get_str(g_xmod->job_arg(j, 0), &n);    // args are 0-based, the callback is not included
    if (!s) { g_xmod->job_fail(j, "text must be a string"); return; }                 // -> callback("text must be a string", nil)
    std::string out(s, n); for (auto &ch : out) ch = (char)toupper((unsigned char)ch);
    XmodValue *res = g_xmod->val_map();                                               // -> callback(nil, { text = "...", length = n })
    g_xmod->val_set(res, "text", g_xmod->val_str(out.data(), out.size()));
    g_xmod->val_set(res, "length", g_xmod->val_int((int64_t)n));
    g_xmod->job_done(j, res);                                                         // xmod owns `res` now
}

static bool xext_init(const XmodApi *api, XmodExt *ext) {                             // called in Meta_Attach, game thread
    return api->register_func(ext, "demo", "add", f_add, nullptr)
        && api->register_async(ext, "demo", "slow_upper", j_slow_upper, nullptr, 0);  // last arg: strand_arg (0 = none)
}
static void xext_shutdown(void) { /* close sockets/handles so blocked workers return; free resources */ }
```

`extensions/xmod_demo/CMakeLists.txt`
```cmake
xmod_extension(xmod_demo demo.cpp)     # more sources can follow; extra libs: target_link_libraries(xmod_demo ...)
```

Build with the normal scripts (`./build_linux.sh`, `./build_windows.sh`): every folder under `extensions/` with a `CMakeLists.txt` is built and
copied to `addons/xmod/dlls/`.

Install:
```
addons/metamod/plugins.ini              linux addons/xmod/dlls/xmod_mm_i386.so        <- xmod FIRST
                                        linux addons/xmod/dlls/xmod_demo_mm_i386.so   <- then extensions
addons/xmod/configs/extensions-demo.ini one line:  demo                               <- the Lua namespace
```

Lua:
```lua
xmod.on("config", function()
  print(xmod.demo.add(2, 3))                                        -- 5.0
  xmod.demo.slow_upper("hello", function(err, res)
    if err then return xmod.error(err) end
    xmod.log(res.text .. " (" .. res.length .. ")")
  end)
end)
```

## API reference (`const XmodApi *g_xmod`)

| group | functions |
|---|---|
| Register (game thread, in `xext_init`) | `register_func(ext, ns, name, fn, user)` · `register_async(ext, ns, name, fn, user, strand_arg)` → 1 ok / 0 failed (reserved namespace, duplicate, bad characters: only `[A-Za-z0-9_]`) |
| Sync call | `call_argc(c)` · `call_arg(c, i)` · `call_return(c, value)` · `call_error(c, "msg")` |
| Async job | `job_argc(j)` · `job_arg(j, i)` · `job_done(j, value)` · `job_fail(j, "msg")` — exactly one of done/fail |
| Build values | `val_nil()` `val_bool(b)` `val_int(i64)` `val_num(d)` `val_str(ptr, len)` `val_cstr(z)` `val_array()` `val_map()` · `val_push(array, v)` · `val_set(map, "key", v)` (take ownership) · `val_free(v)` only for values you never handed over |
| Read values | `val_type(v)` → `XV_NIL/BOOL/INT/NUM/STR/ARRAY/MAP` · `val_get_int(v, def)` · `val_get_num` · `val_get_bool` · `val_get_str(v, &len)` (NULL if not a string) · `val_len(v)` · `val_at(array, i)` · `val_get(map, "key")` · `val_key(map, i)` / `val_val(map, i)` |
| Any thread | `post_main(fn, user)` · `emit_event("name", args_array)` (fires `xmod.on("name", …)`, takes ownership) · `log(msg)` · `log_error(msg)` · `is_main_thread()` |
| Hooks from C (0.4.1+, game thread) | `has_handlers("event")` · `fire_hook_sync("event", args_array, &out)` — runs Lua handlers **now** like Ham/ReAPI: `out.code` (HC_*), `out.has_num/num`, `out.has_str/str`, `out.set_mask/set_val[]` (from `xmod.hook.set_arg`). Check `XMOD_EXT_HAS(g_xmod, fire_hook_sync)` |
| Game helpers, any thread | `color_chat(player_id, text)` (0 = all) · `client_print(player_id, "console"\|"center"\|"chat", text)` |

Argument values belong to xmod: read them, never free or keep them after the function returns (copy strings).
Reserved namespaces: `core player ent mem trace msg cmd cvar timer kv fs sound precache fullpack hook reapi ham stats ext async`.

## Patterns

```cpp
// (a) options table:  xmod.demo.fetch(url, { timeout = 3 }, cb)
const XmodValue *o = g_xmod->job_arg(j, 1);
double timeout = (g_xmod->val_type(o) == XV_MAP) ? g_xmod->val_get_num(g_xmod->val_get(o, "timeout"), 10.0) : 10.0;

// (b) handles + strand
static std::mutex g_mu; static std::map<int64_t, std::shared_ptr<Thing>> g_things; static std::atomic<int64_t> g_next{1};
api->register_async(ext, "demo", "open",  j_open,  nullptr, 0);
api->register_async(ext, "demo", "use",   j_use,   nullptr, 1);   // strand on argument #1 = the handle
api->register_async(ext, "demo", "close", j_close, nullptr, 1);

// (c) push events to Lua from a long-running worker
XmodValue *a = g_xmod->val_array(); g_xmod->val_push(a, g_xmod->val_int(percent)); g_xmod->emit_event("demo_progress", a);

// (d) engine work after blocking work
struct Ctx { int id; std::string text; };
static void on_main(void *u) { Ctx *c = (Ctx *)u; /* game thread: engine calls allowed */ delete c; }
g_xmod->post_main(on_main, new Ctx{id, text});
```

## What Lua sees

- Scripts load **before** extensions attach: extension functions exist from `config` / `init` / gameplay on. List your namespace in
  `extensions-<name>.ini` so `local d = xmod.demo` is valid at load time (a stable table that fills in later).
- Calling a function of a missing extension raises a clear Lua error. Check with `xmod.ext.available("demo" [, "add"])`. `xmod ext` lists them.
- Async calls return a job id; `xmod.async.cancel(id)`; `xmod.async.stats()`.
- Since 0.4.2 time inside your sync function does not count towards `xmod_script_timeout` — but it still blocks the frame.

## Checklist

- [ ] Every sync function is non-blocking; anything that can wait is async.
- [ ] No engine / Lua access in worker code; shared state behind a mutex.
- [ ] Every async code path ends in exactly one `job_done` or `job_fail`.
- [ ] Arguments validated; useful error texts.
- [ ] Handle functions use `strand_arg`; handle tables use `shared_ptr`.
- [ ] Limits on sizes, timeouts, counts that scripts control. Secrets come from a config file, not from Lua.
- [ ] `xext_shutdown` unblocks workers (xmod waits up to 5 s).
- [ ] Third-party libraries linked statically or loaded at run time with a clear error. **GoldSrc is 32-bit**: 64-bit libraries cannot load.
- [ ] Builds on Linux (gcc `-m32`) and Windows (MinGW, as `build_windows.sh`).
- [ ] Tests in `test/` (like `test/hello_test.lua`, run `test/run_ext.sh` with the mock engine).

## Limits

- Values nest at most 8 levels, ~200 000 items; no functions, userdata, coroutines.
- Lua integers are 64-bit; floats are doubles. `val_get_int` accepts floats with an integral value.
- Results are delivered within a per-frame budget (`xmod_async_budget_ms`).
- If you also need engine/game hooks in the same plugin, don't include `xmod_ext_glue.h`; write the Metamod entry points yourself (see
  xmod's `src/main.cpp`) and call `xmod_ext_connect()` / `ext_register()` / `ext_unregister()`.
- The API struct only grows at the end: `g_xmod->abi_version` is 1; check `g_xmod->size` before using a later field.
