# Arma Balance

**Newest download: [Test build 7](https://github.com/iceman573/Arma-Balance/releases/tag/test-7)** with US and England servers. Everyone you play needs the same build.

A fan-made balance fork of [Jstackzz's MK-3D-rollback](https://github.com/Jstackzz/MK-3D-rollback) for Mortal Kombat: Armageddon (Xbox). It only fixes things you could not get out of. The rest is meant to feel like Arma.

**This is a test build.** Try it, break it, and say what feels wrong.

## Download

Get `Arma-Balance-Test-6.zip` from the [Releases](../../releases) page. Windows, 64-bit.

**No game files are included.** You need a disc image of your own Xbox copy of Armageddon.

**Have an older build?** Close it, then unzip this one over your old folder and say yes to replacing files. Your account and settings stay. If it asks to build the game again, let it.

## Chess Kombat (test)

Deception's Chess Kombat, made for Armageddon and played online. You move your fighters around a board in your browser, and every attack is a real fight in Arma. Pieces keep the damage they took, and losing your Leader loses the game.

Get `Arma-Balance-Chess-Test-1.zip` from the [Releases](../../releases) page. Both players, and anyone watching, need it. It is separate from the normal test build, and it can still play normal matches against build 6.

## What's new

- **Test build 6:** fights play the same. This one is about lobbies and the launcher.
  - Holding or mashing A as the online select screen opens no longer picks a fighter for you (player 2 kept getting Sektor).
  - The launcher does less during a match, which may help if yours got stuck when one ended. If it still does, it writes down where and sends that to the server when you next sign in. Nothing personal is in it.
  - Watching a match no longer jumps in front of whatever else you are doing.
  - On the server, for everyone: leaving a lobby and coming back no longer replays the last match, and one stuck launcher no longer holds a lobby up for minutes.
- **Test build 5:** after two air cancels, 1,1,3,4 can end in its throw again. Build 4 knocked them away on the 3. 1,1,2 ends as it did. Found by a player. Watching other people's matches works again too.
- **Test build 4:** two air cancels per combo again, and a different ending. After the second one your next air string is the game's own finishing version, and its last hit knocks them far away. From player feedback.
- **Test build 3:** one air cancel per combo instead of two, and a better ending. The next air string lands in full, and its last hit knocks them away with one of the game's own reactions instead of slamming them on the first hit. From player feedback.
- **Test build 2:** going over the air cancel limit slammed the other player over and over instead of once. Now the first slam ends the combo. Found by a player.
- **Test build 1:** the first four fixes.

## What it changes

| | Before | Now |
|---|---|---|
| **Air cancel infinites** | You could get juggled forever | Two cancels per combo. After the second, your next air string still lands, and its last hit ends the combo: 1,1,2 knocks them away, 1,1,3,4 throws them |
| **Kenshi's 3,3 infinite** | Holding block didn't always work | Standing block works again, like on Wii |
| **Throw loops** | You could be thrown again before you could move | You can't be thrown again until you can act |
| **Hit after your breaker** | Up close, you couldn't block the wakeup | You can block it, if you guess stand or crouch right |

Damage and wakeups are the same. Insta-kill stage traps are off online unless both players turn them on, or the lobby host does.

## How to play

1. Unzip the whole folder. Don't run it from inside the zip.
2. Start `MK3DLauncher.exe`.
3. Use **BUILD GAME** with your disc image. The first start takes a few minutes with a black window.
4. Make an account and log in. It has its own server and its own accounts, so use a new password you don't use anywhere else.
5. Go to **Kasual** and press **FIND MATCH**.

Windows may warn you about it, because the build isn't signed. Only download it from this page. The SHA-256 of the zip is in the release notes if you want to check it.

It can't play against the official version.

## Good to know

- Builds 5 and 6 can play each other. Anything older has to update.
- Matches go through the server, so players don't see each other's IP address.
- Breaking an air combo is not changed yet.
- It's a small test server, so it may be offline at times.

## Credits

Built on MK-3D-rollback by Jstackzz and its contributors (MIT license, see `LICENSES` in the zip). Please don't send them bug reports about this fork.

This is a free fan project. It is not made or supported by the original project, Midway or Warner Bros. Mortal Kombat belongs to its owners.
