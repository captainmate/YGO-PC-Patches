# Yu-Gi-Oh! Power of Chaos Trilogy Remake – Updates

Fan-made Power of Chaos style game. This page hosts the game updates ([Releases](https://github.com/captainmate/YGO-PC-Patches/releases)).

**The game updates itself every time you start it** (it needs an internet connection). If the update does not run for you, follow the guide below.

[Magyar útmutató lent ↓](#magyar-útmutató)

---

## Manual update (English)

### 1. Download

Open the **[latest release](https://github.com/captainmate/YGO-PC-Patches/releases/latest)** and, under **Assets**, download **`patches_b2.zip`**. Do not extract it.

This one zip already contains **all patches** (1 to the newest) – you do not need to download the patches of the older releases one by one. Single `patch_N.pck` files do not work on their own: the game only accepts the whole chain, with no patch missing.

### 2. Install – the easy way (inside the game)

1. Start the game.
2. In the main menu click the **Update** button (blue circular arrows, bottom left, next to the Changelog and Achievements icons).
3. Click **Install downloaded zip...** and pick the `patches_b2.zip` you just downloaded.
4. When it says *Installed patch …*, click **Restart now**.

### 2b. Install – by hand

1. In the Update window click **Open patches folder** (it opens the right folder for you). On Windows this is:

   `%APPDATA%\Godot\app_userdata\Yu-Gi-Oh! Power of Chaos Trilogy Remaster\patches_b2\`

   (paste that into the Explorer address bar)
2. Extract **all files** of the zip into that folder and replace the existing ones.
3. Start the game again.

Your saved game, decks and collection are **not** touched by an update.

### A new full game version

Normally a small patch is enough. Only when the game tells you *"A new game version is available, please download the full game again"* do you need a new full download: get it from the newest release (see its notes), replace your old game folder with it, and start it – it will then update itself. Your save stays in the same `Godot\app_userdata\...` folder.

### The game cannot update itself – why?

- **TLS / certificate error** – the system date or time is wrong, your antivirus scans HTTPS ("web shield" / SSL scanning), or a VPN / proxy is in the way. Fix that, or just use the manual update above.
- No internet connection, or a firewall blocks the game.
- A file called `no_update.txt` next to the game's `.exe` turns the updater off – delete it.

---

## Magyar útmutató

A játék **minden indításkor magától frissít** (internet kell hozzá). Ha nálad ez nem működik, kövesd az alábbi lépéseket.

### 1. Letöltés

Nyisd meg a **[legutóbbi kiadást](https://github.com/captainmate/YGO-PC-Patches/releases/latest)**, és az **Assets** alatt töltsd le a **`patches_b2.zip`** fájlt. Ne csomagold ki.

Ez az egy zip már **az összes patchet** tartalmazza (az 1.-től a legújabbig) – a régebbi kiadások patchjeit nem kell egyenként letöltened. Az önálló `patch_N.pck` fájlok egyedül nem működnek: a játék csak a teljes láncot fogadja el, hiányzó patch nélkül.

### 2. Telepítés – egyszerű mód (a játékon belül)

1. Indítsd el a játékot.
2. A főmenüben kattints az **Update** gombra (kék körkörös nyilak, bal alul, a Changelog és az Achievements ikon mellett).
3. Kattints az **Install downloaded zip...** gombra, és válaszd ki a most letöltött `patches_b2.zip` fájlt.
4. Ha kiírja, hogy *Installed patch …*, kattints a **Restart now** gombra.

### 2b. Telepítés – kézzel

1. Az Update ablakban kattints az **Open patches folder** gombra (a jó mappát nyitja meg). Windowson ez:

   `%APPDATA%\Godot\app_userdata\Yu-Gi-Oh! Power of Chaos Trilogy Remaster\patches_b2\`

   (beírhatod a Windows Intéző címsorába)
2. Csomagold ki a zip **összes fájlját** ebbe a mappába, a meglévőket cseréld le.
3. Indítsd újra a játékot.

A mentésedet, a paklijaidat és a gyűjteményedet a frissítés **nem érinti**.

### Új teljes játékverzió

Általában elég egy kis patch. Csak akkor kell új teljes letöltés, ha a játék ezt kiírja (*"Új játékverzió érhető el. Kérlek töltsd le újra a teljes játékot."*): töltsd le a legújabb kiadásból (lásd a leírását), a régi játékmappát cseréld le rá, és indítsd el – utána magától frissít. A mentésed ugyanabban a `Godot\app_userdata\...` mappában marad.

### Miért nem frissít magától?

- **TLS / tanúsítvány hiba** – rossz a gép dátuma vagy ideje, a vírusirtó átvizsgálja a HTTPS forgalmat (webvédelem / SSL scan), vagy VPN / proxy van útban. Javítsd ezt, vagy használd a fenti kézi frissítést.
- Nincs internet, vagy tűzfal tiltja a játékot.
- Ha a játék `.exe` fájlja mellett van egy `no_update.txt`, az kikapcsolja a frissítőt – töröld.
