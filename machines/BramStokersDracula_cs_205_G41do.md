#### Software setup

- Reset to Factory Default.
- U8 Reset to Factory Default.
- U9.07 Install 3-ball
- U9.10 Install Novelty.
- A3-17: Free Play: ON

#### Standard Adjustments

- 3 Ball (A.1-01)
- Extra Ball Limit: NO EXTRA BALLS. (A.1-03)
- Special award: POINTS. (A.1-15)
- Tournament play: YES (A.1-26)
- Game Restart: NEVER (A.1-33)
- Disable coin door switch if necessary.

#### Feature adjustments

- Ball Save Time: 4 (A.2-11) (TD Choice BUT DO NOT SET TO 0 software bugs and this also set MB saver time)
- Lock Difficulty: Hard (A.2-10) (TD Choice)
- Mystery Awards are very uneven even with Tourney Play turned on. When using stock roms. Best you can with no hardware mods is time 1 sec and on start off
- Video Mode Difficulty: one notch harder than default (A.2-24)
- Free Play: ON (A.3-17)

## Custom ROM L-3M


### Bug fixes

1. **Tilt warning near a drain no longer skips the end-of-ball bonus.**
   In stock L-1, a tilt warning (the "DANGER" message) taken as the ball drains can block the bonus screen and its award, so the game jumps straight to the next ball. The display and sound message queue is now cleared when the bonus starts, and a warning that arrives during the bonus is still counted but its message is not shown.

2. **The ball no longer ends early while a ball is being staged or reloaded.**
   The stock feeder loop ends the ball as soon as its count of accounted-for balls reaches 4. A ball crossing the center opto (switch 82) or the pocket switches during a reload can push that count to 4 for an instant and end the ball, or the whole game, with a ball still on the playfield. The count must now hold for **6 consecutive checks** before the ball can end. Trade-off: a normal drain now ends the ball about a quarter of a second later than stock.

3. **Video mode during multiball no longer kills the flippers with no way back.**
   In stock L-1, video mode can start while multiball is running and the flippers go dead. A ball that drains while the flippers are off is lost. Now, while video mode runs, the ball saver is forced on and its timer is held (frozen), so a ball that drains during video mode is returned afterwards.

4. **Short post-video ball save.**
   After video mode ends, the ball saver stays active for about 1 second (grace time included) and then stops. It does not restart at the full Ball Saver time, and it does not stay longer than it should later in the game.

5. **Stacked Multi-Multiball no longer carries a multiplier counter into the next game.**
   The multiball counter was never cleared when a game ended mid-multiball, so a new game could start with it still at 2. The counter is now cleared whenever all four balls are home in the trough, which includes the start of a new game. See "Known issues" for the related hold-Start restart problem.

6. **Video mode can no longer start while the Mist ball is moving.**
   In the short gap between knocking the Mist ball off the magnet and the Mist multiball fully starting, a loop shot could start video mode and strand the ball. Video mode start is now skipped while the Mist start-up tasks (magnet hold and multiball start sequence) are running. Once the multiball is fully running, the stock game already blocked video mode, and that is unchanged.

#### Known issues and limitations of the custom rom L-3M

- **Hold-Start restart can still carry some scoring state from the old game.** Example: after stacking multiballs, holding Start on ball 2 or later restarts the game, but the first skill shot on the new ball 1 can still offer a doubled value (2 million instead of 1 million). The ROM already clears the multiball counter, the per-player data block and the Playfield multiplier task, and runs the game-end cleanup before restarting, but the exact variable that holds the doubling was never found. **That is why Game Restart defaults to NEVER**, which also removes restart as a way to cheat. If you turn it on, restart behavior is **unverified**.
- **The ball save light does not flash during video mode.** The lamp goes dark in video mode and could not be driven with the normal lamp calls.
- **Multiball ball save time is not its own setting yet.** It still follows the main Ball Saver setting.
- **Mystery is not balanced per player in order.** Tournament Play only fixes the award at #2.
- **Hold-off of ball re-plunges during video mode is not implemented.**

Source: [WA Pinball Machine Notes](http://wapinball.net/setups/) and others
