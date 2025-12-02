# Bot Match behavior overview

## How Bot Match is launched
- The battle mode menu calls `SelectBattleMode.StartSelectBattleDeck(true)` when **Bot Match** is chosen. That sets `ContinuousController.instance.isAI` to `true` and triggers the battle scene load via `StartBattleCoroutine`.
- During battle initialization, `GManager.AwakeCoroutine` mirrors that flag into `GManager.IsAI`, and the flag defaults to `true` if Photon networking is unavailable. With `IsAI` set, the turn state machine auto-creates a one-player Photon room.

## How the bot makes choices
- There is no standalone AI module. Instead, selection helpers check `GManager.instance.IsAI` and auto-pick random legal options:
  - `SelectCardEffect` collects valid targets, picks a random subset, and ends selection.
  - `UserSelectionManager` auto-selects random responses for integer/bool prompts.
  - `SelectAttackEffect` randomly chooses attack targets, with a small heuristic to favor attacking over security.

## Deck usage
- Because the flow mirrors the normal multiplayer startup and only swaps selection input for random choices, the bot typically uses the same deck list as the player rather than a distinct AI deck. Changing that would require altering how decks are assigned during battle setup so the AI gets its own list.

## Photon view IDs and stubbing
- `PhotonView.ViewID` is the unique network identifier Photon assigns per `PhotonView` component. Each card instance gets its own `ViewID` during `CardSource.SetUpCardIndex` (`ViewID = CardIndex + 60`), so IDs are per-card (and other Photon-enabled objects), not just “player 1 vs player 2”.
- To run without Photon you can stub a small surface area (well under 50 members). These are the calls touched in the scripts:
  - `PhotonView`
    - Property: `ViewID` (get/set)
    - Method: `RPC(string methodName, RpcTarget target, params object[] parameters)`
  - `PhotonNetwork` static members
    - Properties/fields: `IsConnected`, `IsConnectedAndReady`, `InRoom`, `InLobby`, `IsMasterClient`, `CurrentRoom`, `LocalPlayer`, `MasterClient`, `PlayerList`, `NetworkingClient`, `PhotonServerSettings`, `NickName`, `GameVersion`, `CloudRegion`
    - Methods: `ConnectToRegion`, `ConnectUsingSettings`, `JoinLobby`, `LeaveLobby`, `CreateRoom`, `JoinRoom`, `LeaveRoom`, `Disconnect`
  - Photon Realtime containers accessed through the above
    - `CurrentRoom`/`LocalPlayer` custom properties dictionary (`CustomProperties` get/set)
    - `CurrentRoom.MaxPlayers`, `CurrentRoom.PlayerCount`, `CurrentRoom.IsVisible`, `CurrentRoom.Name`
    - `LocalPlayer.IsMasterClient`, `LocalPlayer.ActorNumber`, `LocalPlayer.NickName`
  - Unity/PUN helpers tied to RPC dispatch
    - The `MonoBehaviourPunCallbacks.photonView` property for making RPC calls
    - `RpcTarget` enum values (`All`, `Others`)
- Everything else in Photon PUN (connection callbacks, serialization, interest groups, etc.) is unused here, so replacing the above members with no-op shims is enough to bypass the dependency for offline testing.
