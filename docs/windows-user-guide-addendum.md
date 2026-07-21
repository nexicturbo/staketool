# Windows User Guide Addendum

This addendum provides the Windows-specific text that can be copied into the Horizen Stake Verification Tool user guide without rewriting the existing Linux-oriented instructions.

## Running the tools on Windows

Download `staketool-windows-1.3.0.zip` from the latest GitHub release and extract it to a folder such as `C:\Users\<you>\Downloads\staketool-windows-1.3.0`. Open PowerShell in that folder before running the commands. The tools are command line applications, so double-clicking `staketool.exe` or `signtxtool.exe` can make the console window close before the output can be read.

To open PowerShell in the extracted folder, right-click the folder background and choose "Open in Terminal" or "Open PowerShell window here". You can also open PowerShell manually and change directories:

```powershell
cd "$env:USERPROFILE\Downloads\staketool-windows-1.3.0"
```

## Create the verification request and transaction

In PowerShell, prefix the executable with `.\` and put the `--payaddress` JSON in single quotes:

```powershell
.\staketool.exe createstakeverification --stake=ztpwi9FUYVjPRFEXsqTZ5zwvtUZCdaUNYy4 --payaddress='[{"address":"ztpwi9FUYVjPRFEXsqTZ5zwvtUZCdaUNYy4","pct":60.00},{"address":"ztjSb53TJSLEG3VBqoBiTiZLkken6nL4ZJN","pct":40.00}]' --system=super
```

For Secure Nodes, use `--system=secure`. For testnet, use `--system=testnet` with testnet addresses and keys.

If you use Command Prompt instead of PowerShell, escape the quotes inside the JSON argument:

```bat
staketool.exe createstakeverification --stake=ztpwi9FUYVjPRFEXsqTZ5zwvtUZCdaUNYy4 --payaddress="[{\"address\":\"ztpwi9FUYVjPRFEXsqTZ5zwvtUZCdaUNYy4\",\"pct\":60.00},{\"address\":\"ztjSb53TJSLEG3VBqoBiTiZLkken6nL4ZJN\",\"pct\":40.00}]" --system=super
```

## Sign the transaction

Run the signing command from the same extracted folder:

```powershell
.\signtxtool.exe signverificationtransaction --privkey=cQ3iBWAa2BwNCAjBWPMRryuib3QbfYwbfhbB8dpJnKShowfXp43x --system=super
```

If you do not pass `--privkey`, the tool prompts for the private key. For an offline signing flow, copy the generated `verificationfiles` folder to the offline Windows machine, run `signtxtool.exe` there, and copy the signed files back to the original machine before sending.

## Send the transaction and verification request

After signing, run:

```powershell
.\staketool.exe sendtxandstakeverification --apikey=xn571c0cf42af2jcbb8dab2fafb973bfd14a2c0dbd --system=super
```

The API key is the Super Node or Secure Node API sub key from the relevant tracking server. The verification request is confirmed after five blocks.

## Useful follow-up commands

List existing stakes:

```powershell
.\staketool.exe liststakes --apikey=xn571c0cf42af2jcbb8dab2fafb973bfd14a2c0dbd --system=super
```

Check an address balance:

```powershell
.\staketool.exe getbalance --stake=ztpwi9FUYVjPRFEXsqTZ5zwvtUZCdaUNYy4 --system=super
```

Cancel a pending request:

```powershell
.\staketool.exe cancelstakeverification --idstake=201 --apikey=xn571c0cf42af2jcbb8dab2fafb973bfd14a2c0dbd --system=super
```

Derive addresses and keys from a seed phrase:

```powershell
.\signtxtool.exe keysfromseed --seed='my seed phrase'
```

Only run private-key or seed-phrase commands on a trusted machine.
