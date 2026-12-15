#### Software Setup

- Reset to Factory Default
- #47 MODERATE Game Difficulty

#### Game Adjustments

- #29 No Buy-In
- #34 3 Tilt Warnings (Verify this means two dangers, 3^rd^ one is a tilt)
- #35 3 Balls per game

#### Other Adjustments

- settings for following are in the tournament up front menu
- Free Play: ON
- Game Restart: NO
- Tournament: ON


#### Custom ROM
Custom ROM's
SUMMARY OF CHANGES FROM STOCK
-----------------------------
BUG FIXES
 1. Fuel trade "Double Your Score" now actually takes the fuel. In stock it
    paid the award and never subtracted any gallons. It now takes 30 gallons.
 2. 20-gallon trade now takes 20 gallons. In stock the trade subtracted only 14.
 3. GPROM checksum: the self-test sums game ROM bytes 0x4000-0xFFFF and compares
    with the word at 0xFFF8. That word was recalculated (now 0x22C3) so the
    memory test reports no GPROM error with the modified code.
 4. Pass/Yield round: if the ball drops through the subway into the pit hole
    right after the round starts (for example from the upper right loop scoop),
    stock treated it as a pit entry that cashed in the minimum award and ended
    the round. The first pit entry after the round starts is now ignored while
    there is no Pass/Yield progress yet; the ball is simply released and the
    round continues. After that (or once progress has been made) pit entries
    work as stock.

NEW / CHANGED ADJUSTMENTS (game adjustments menu)
 Items 1-83 keep their stock behavior except slot 52, below. Two items are
 added at the end of the list (the menu now has 85 items).

 Item 52  POST UPS PER BALL   (was GAME INACTIVITY TIMER)
    Range 0-9, default 5 (the stock default for that slot).
    Limits how many times the LEFT SIDE ROLLOVER can raise the center post per
    ball. The count resets at the start of every ball. 0 = the rollover never
    raises the post.
    Stock instead capped it by the number of completed pit stops per game
    (about 5), which was never reset per ball.
    The old inactivity timeout is removed from the game code (the game never
    times out), which is why this slot could be reused.

 Item 84  TILT WARN NO PIT    (new, OFF/ON, default OFF = stock)
    Stock: a tilt warning forces the ball to the pit (pit stop) like running
    out of fuel. ON: tilt warnings no longer force a pit stop.

 Item 85  TRADES IN TOURNAMENT (new, OFF/ON, default OFF = stock)
    Stock tournament mode never offers the fuel trade awards (the Super
    Jackpot trade and Double Your Score trade). ON: those offers are allowed in
    tournament mode, using the same fuel requirements as the normal game.

 The new items store their values in two new NVRAM bytes (0xD92, 0xD93). The
 adjustment validation/restore code was extended to cover them; a restore
 puts them back to OFF.

TOURNAMENT MODE BALANCE CHANGES
 (Tournament mode = flipper-hold tournament start or the cabinet tournament
  switch with the tournament adjustment, exactly as stock detects it.)
 5. Double Your Score trade cooldown: if the player declines the trade (takes
    the 100 million), the trade is not offered again until about 6 more award
    shots have happened. The counter is per player and is reset at the start of
    each game, so declining over and over cannot be milked.
 6. Mystery award in tournament mode no longer just pays one fixed award
    (stock: "All Targets" the first time, then 50 million every time after).
    It now hands out the normal Mystery awards until they have been collected,
    then 50 million.
 7. Race Strategy in tournament mode no longer always pays 20 million. It
    rotates through nine awards, in this order, per player, with no repeats
    until the list wraps:
      20 million, Jackpot, 1 gallon, Kick Save, 3 gallons, Advance Super
      Jackpot, POST UP, Pass 3 Cars, 10 gallons.
    "5 Jackpots" is deliberately not in the list. Kick Save is skipped (the next
    award is used instead) if a kick save is already lit.



Source: [WA Pinball Machine Notes](http://wapinball.net/setups/) and others
