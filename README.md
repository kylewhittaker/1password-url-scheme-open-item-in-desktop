# 1Password URL Scheme

I couldn't find any documentation on building a URL scheme to open an item in the 1Password desktop app from the command line, so I've documented it here.

## Why this exists

I have a bash script that creates a new 1Password item as a result of another workflow and I wanted to view it 1Password so I can easily use the credentials in a following step.

## Open Item in 1Password Desktop

> Tested on macOS only — 1Password v8.12.10

```
onepassword://open/i?a={{ACCOUNT_ID}}&v={{VAULT_ID}}&i={{ITEM_ID}}&h={{ACCOUNT_DOMAIN}}
```

### Parameters

**`ACCOUNT_ID`**
Your account ID. Run `op account get` and use the `ID` field.

```
$ op account get
URL:       myteam.1password.com
Email:     user@example.com
User ID:   ABCDE12345ABCDE12345ABCDE1
ID:        ZYXWV98765ZYXWV98765ZYXWV9   ← use this
```

---

**`VAULT_ID`**
The ID of the vault containing the item. Run `op vault get <vaultName>` and use the `ID` field.

```
$ op vault get Personal
ID:          VAULTID1234567890ABCDE
Name:        Personal
...
```

---

**`ITEM_ID`**
The ID of the item you want to open. Run `op item get "<itemName>" --vault <vaultName>` and use the `ID` field.

```
$ op item get "My Login" --vault Personal
ID:          ITEMID1234567890ABCDE
Title:       My Login
...
```

---

**`ACCOUNT_DOMAIN`**
Combine the `URL` value from `op account get` with the appropriate regional 1Password domain:

| Region       | Domain suffix    |
| ------------ | ---------------- |
| US (default) | `.1password.com` |
| Canada       | `.1password.ca`  |
| EU           | `.1password.eu`  |

For example, if your `op account get` URL is `myteam.1password.com`, your `ACCOUNT_DOMAIN` is `myteam.1password.com`.

---

### Full Example

```
onepassword://open/i?a=ZYXWV98765ZYXWV98765ZYXWV9&v=VAULTID1234567890ABCDE&i=ITEMID1234567890ABCDE&h=myteam.1password.com
```
