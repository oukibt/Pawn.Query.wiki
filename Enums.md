# **Enums**

```pawn
enum Query_HookType
{
	QHOOK_INFO,
	QHOOK_RULES,
	QHOOK_PLAYERS,
	QHOOK_DETAILED_PLAYERS,
	QHOOK_PING,
};
```

Used in the EnableHookQuery function to pass the hook type

---

```pawn
enum Query_Players
{
	PQ_pName[MAX_PLAYER_NAME],
	PQ_pScore,
};
```

Used to form a players data array

---

```pawn
enum Query_DetailedPlayers
{
	PQ_dID,
	PQ_dName[MAX_PLAYER_NAME],
	PQ_dScore,
	PQ_dPing,
};
```

Used to form an array of detailed player data

---

```pawn
enum Query_Rules 
{
	PQ_rName[MAX_RULE_LENGTH],
	PQ_rValue[MAX_RULE_LENGTH],
};
```

Used to form an array of server rules