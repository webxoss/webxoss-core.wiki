# Overview

![WEBXOSS main loop](http://www.plantuml.com/plantuml/svg/dL9DZzCm4BtxLppjgOcsZlWuvO0MoWfMGkgA2e7KpS5DfesrYMFi2Q4W_ZjnKelqoYdlpVWzlnddphDotBUDg7L5eDRo6HNvqcdBkZDYdnPOly63qQnLet-H-0TpR1mf9ZmswapEtsAZN3L-Y4kvE1SCTiIzlJyUgMIVuwHQajFLgqHSjtP4sEzhPklpB3jfhlk3BBis6-Zmi_C-VjTbvoWRzBFEBjhrHsMgHfiJvW8YBughEqAS3wgbJrrdHGInkFr1BiUxCqhL1EqSTT1cbTm-cOCZzGok2SseaK9u3lD74_mMm5owiRNo97suzmRAup7mAOO0BbjTrXOajBxOYGj458fRhibDp0iiMMZUcofA8bmOZOiTD9SrxFHMJsRrbQOPmRNsIDD1XwskaZJ5j_U9-2CMgwcwmOIVO9lZXGnhFVKMdO7oPrDEBbwEZl_nT6-3mteJ731XJBWe4l6m3V7BHfFX72ybFjFtdZn36zkpc1kun7ebiIDJpRqWZPdZ43bU1mVVjmHrP7BeFRdvl1HtexPlcxy0)

<details>
  <summary>Image source</summary>

  Powered by [plantuml](https://plantuml.com).

  ```plantuml
  @startuml
  hide empty description
  [*] -> Initialize
  Initialize: Create Players, Cards, etc.
  Initialize -> SetupEffects: game.start()
  SetupEffects: See [[https://github.com/webxoss/webxoss-core/wiki/Effects-Handling Effect Handling]]
  SetupEffects -> GameLoop
  GameLoop -> GameOver: By calling game.win(),\nbreak the loop.

  state GameLoop {
    state "phase.setup" as PhaseSetup
    [*] -> PhaseSetup
    PhaseSetup -> UpPhase
    UpPhase -> OtherPhases
    OtherPhases -> EndPhase
    EndPhase -> UpPhase: Switch player\n(We call this **wixoss()** XD)
  }

  GameLoop -down-> IO: 1. Hangup on async calls.\n(See [[https://github.com/webxoss/webxoss-core/wiki/Async-Calls Async Calls]])
  IO -> client: 2. Request input
  client -> IO: 3. Send input
  IO -down-> GameLoop: 4. Resume after user input.
  @enduml
  ```
</details>

# Description

A WEBXOSS game is initialized by calling `Game()` constructor. Once started, it setup all the Effects(*See [Effect Handling](https://github.com/webxoss/webxoss-core/wiki/Effects-handling) for more details.*) and ran into the main loop.

The loop starts with `phase.setup`, *deciding first hand player, giving initial hands and life bursts, etc*, then loops over phases(From `UpPhase` to `EndPhase` then switch player and back to `UpPhase`) infinitely, which was interrupted when:

1. Requiring user input;

    In WEBXOSS, a function call which requires user input was called an **async call**. When called, it pauses the loop until having received user input. We will discuss this in [Async Calls](https://github.com/webxoss/webxoss-core/wiki/Async-Calls).

2. Calling `game.win()`.

    `game.win()` might be called anywhere. Once called, we break the loop, send messages to client, end the game.
