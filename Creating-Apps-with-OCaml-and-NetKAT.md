There are two dialects for Frenetic-based SDN apps in OCaml: NetKAT and Ox.  NetKAT is the easier path by far.  For a more complete introduction, see the [Frenetic Tutorial](http://frenetic-lang.github.io/tutorials/NetKATRepeater).

Here's a template to start off:

```
open Core.Std
open Async.Std
open Frenetic_NetKAT

let initial_policy : policy = Mod(Location(Pipe("controller")))

let rec handle_events event =
  event () >>=
  fun evt ->
    let response = Frenetic_NetKAT_Json.event_to_json_string evt in
    printf "%s\n%!" response;
    handle_events event

let _ =
  let module Controller = Frenetic_NetKAT_Controller.Make in
  Controller.start 6633;
  Controller.update_policy initial_policy;
  don't_wait_for(handle_events Controller.event);
  never_returns (Scheduler.go ());
```

