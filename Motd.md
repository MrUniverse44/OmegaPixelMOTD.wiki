# Configuration
## Motd Type
* All motds (Normal, Whitelist, Blacklist, Outdated-Server and Outdated-Client) have two different types **DEFAULT** and **HEX**, Hex motds have added **-hex** in the motd file.

### Hex
Hex Syntaxes are different depending on the platform (Bungee, Spigot, Velocity)

#### BungeeCord Syntaxes:

[Click here for link](https://github.com/Phoenix616/MineDown#syntax)

#### Spigot Syntaxes (Syntaxes are from [IridiumColorAPI Usage](https://github.com/Iridium-Development/IridiumColorAPI#usage))
```
Gradient Syntaxes:

<GRADIENT:2C08BA>Cool string with a gradient</GRADIENT:028A97>

The number after the rainbow represents the saturation

<RAINBOW1>THIS IS A REALLY COOL Rainbow</RAINBOW>
<RAINBOW100>THIS IS A REALLY COOL Rainbow</RAINBOW>

Solid Syntax:

<SOLID:FF0080>Cool RGB SUPPORT
```
### Velocity Syntaxes

Velocity Syntaxes are only from SlimeColorAPI

## SlimeColorAPI

SlimeColorAPI is my own hex system, these syntaxes works on BungeeCord, Velocity and Spigot but this system is in BETA, for Velocity this is the unique system!
```
Gradient Syntax:

%(slimecolor start:33B8FF)TEST WITH THE NEW GRADIENTS(end-point:1406EE add:bold add:italic add:underline add:strikethrough)%

Solid Syntax:

%(slimecolor solid:33B8FF)TEST WITH THE SOLID SYNTAX(end-point add:bold add:italic add:underline add:strikethrough)%
```

**add**: is optional
___
you can use 5 "add(s)" for bold,italic,underline,strikethrough,magic

magic = &k

bold = &l

italic = &o

underline = &n

strikethrough = &m