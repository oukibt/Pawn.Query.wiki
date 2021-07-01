# **Natives**

```pawn
native EnableHookQuery(Query_HookType: Type, bool: enable);
```

Arguments:
```pawn
Query_HookType: // Type - The query type for setting the interception
bool: enable // true to start interception, false to complete interception
```

<br>

Allows to start hooking one of the available query.

---

```pawn
native SetServerPlayers(const Players[][Query_Players], const size = sizeof Players);
```

With this function you can add players to the server.

---

```pawn
native SetServerRules(const Rules[][Query_Rules], const size = sizeof Rules);
```

With this function you can set server rules.

---

```pawn
native SetServerInformation(bool: havePassword, MaxPlayers, const hostname[], const gamemode[], const language[]);
```

With this function you can set server information.

---

```pawn
native SetServerDetailedPlayers(const DetailedPlayers[][Query_DetailedPlayers], const size = sizeof DetailedPlayers);
```

With this function you can send detailed players data.

---

```pawn
native SendPing(bool: send);
```

With this function you can pause sending ping.