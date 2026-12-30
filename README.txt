================================================================================
Ultimate Bank - Guild Bank Inventory Management for WoW Classic Era, TBC, MoP
                and WoW Forever (formerly TOG Bank / TOGBankClassic)
================================================================================

Version: 1.11.1
Authors: Dominion-Myzrael, GrumpyPlayers (SG Soul), Lothsahn, Huntmehuntme,
         Pimptasty
Website: https://www.curseforge.com/wow/addons/togbankclassic

================================================================================
WHAT IS ULTIMATE BANK?
================================================================================

Ultimate Bank is a powerful addon that allows you to view and manage the
combined inventory of multiple guild bank characters without logging into
each one. Perfect for guilds that use character banks instead of (or in
addition to) the guild vault system.

SUPPORTED GAME VERSIONS:
- WoW Classic Era
- WoW The Burning Crusade
- WoW Mists of Pandaria Classic (new in 1.6.1 -- it loads, but the guild
  features have not been tested there yet; please report anything odd)
- WoW Forever (new in 1.7.1 -- checked on one bank character; syncing
  between several players there has not been tried yet, so please report
  anything odd). The minimap button library comes built in on WoW Forever.

All are published from the same source, so the features, commands and
interface are identical on every version. CurseForge serves the correct
build automatically for whichever version you install it under.

KEY FEATURES:
- One Guild Bank window: every bank character's items as one sortable list,
  with filters across the top (search, bank, type, slot, quality, level,
  usable by me), plus Bankers, Requests, Log and Shopping List tabs - a List
  Setup tab for whoever edits the shopping list, and a Shop tab for a guild
  bank that sells
- A guild shopping list (replaces the GuildShoppingList addon): what the
  guild wants crafted or gathered, every reagent it takes, what the bank and
  the [GSL] character already hold and what is still missing; click a row to
  order it, and a Reagent Tracker window to gather by
- A "Window and Text Size" slider (80% to 200%) that enlarges every Ultimate Bank
  window's writing, icons and rows together (below 100% the writing shrinks;
  a window's smallest size stays what it is at 100%)
- A guild shop: estimates from your price sources, shop orders, an officer's
  open/closed sign and a percentage discount, single items taken off sale
- Donation points: what you mail to a bank character earns points on a board
  the whole guild shares, valued once at a rate the officers set
- One guild price list, published by an officer-named price authority, so
  everyone values the same item the same way
- One bank across sister guilds (listed in the Guild Roster addon): their
  bank characters, orders and fills cross between the guilds on their own;
  each guild keeps its own officer settings, a sister member who logs off is
  replaced by the next one online at once, and /togbank ssync syncs now
- Escape closes every open Ultimate Bank window (a setting turns that off)
- Shift-click and Ctrl-click on items work as they do everywhere in the game
- Officers can say who runs each bank character; everyone sees it on hover
- Search across all bank characters simultaneously
- Request items from guild banks via in-game mail
- One Fulfill button that collects from the bank AND attaches to mail; a
  Fulfill Oldest envelope that works the queue for you, one mail per person
- A Mailbox window: your inbox as rows, take an item with a click, take only
  what open orders need, return a mail to its sender
- Bank characters can hide items from the guild (right-click), or every
  soulbound item at once
- "Highlight needed items" greys out everything in a bank character's bags
  and bank that no open order needs
- A bank log: deposits, withdrawals, money and every request event, with who
  was on each side - and handed to Ultimate Tools for the long history
- Guild-wide request limits for fair resource distribution (officers only),
  enforced however an order is placed
- A filled order reaches every guildmate's Requests tab the moment it is
  filled, ahead of the bulk sync
- Automatic synchronization with other guild members using the addon
- Catching up on a bank you already hold sends only what changed
- Bank contents sent as compact numbers, not item links - 85% less data
- Every bank character has a permanent four-digit number, so the guild-wide
  check-in is a few hundred bytes and an offer is a single message
- No transfer at all between members whose copies already match
- The Bankers tab and bank tabs tell you whether your copy is current
- A bank character is told when their latest update has reached the guild,
  so they know when it is safe to log off
- Sync pauses in a raid group (and says so); a setting keeps it running
- Persistent debug logging system for troubleshooting
- Works seamlessly with multiple bank alts

================================================================================
INSTALLATION
================================================================================

METHOD 1: CURSEFORGE APP (RECOMMENDED)
---------------------------------------
The easiest and most reliable way to install and keep Ultimate Bank updated:

1. Download and install the CurseForge App from:
   https://download.curseforge.com/

2. Open the CurseForge App and go to "World of Warcraft"

3. Select your game version from the dropdown -- "World of Warcraft
   Classic Era", "World of Warcraft Burning Crusade", "World of Warcraft
   Mists of Pandaria Classic", or WoW Forever

4. Go to the "Get More Addons" section

5. Search for "Ultimate Bank" (formerly TOGBankClassic)

6. Click "Install" on the Ultimate Bank addon

7. Launch the game through the CurseForge App
   (or type /reload if already in-game)

8. The addon is now installed and will automatically update when new
   versions are released!

BENEFITS OF CURSEFORGE APP:
- Automatic updates when new versions are released
- Easy one-click installation
- Manages addon dependencies automatically
- Safe and verified addon downloads
- Works with all your WoW addons in one place


METHOD 2: MANUAL INSTALLATION (NOT RECOMMENDED)
------------------------------------------------
Only use this method if you cannot use the CurseForge App:

1. Download Ultimate Bank from CurseForge:
   https://www.curseforge.com/wow/addons/togbankclassic/files

2. Extract the downloaded ZIP file

3. Copy the TOGBankClassic folder to your WoW addons directory:
   Classic Era:      World of Warcraft\_classic_era_\Interface\AddOns\
   Burning Crusade:  World of Warcraft\_anniversary_\Interface\AddOns\
   MoP Classic:      World of Warcraft\_classic_\Interface\AddOns\
   WoW Forever:      the Interface\AddOns folder of your WoW Forever install

   Download the file matching your game version -- CurseForge lists a
   separate Classic Era, Burning Crusade, MoP Classic and WoW Forever build
   on the Files page. Install LibDBIcon-1.0 and the other required libraries (see
   Libraries Used at the end) the same way; the app does this for you.

4. Restart World of Warcraft (or type /reload if already in-game)

5. The addon is now installed and ready to configure

NOTE: Manual installation means you must manually download and install
      updates. You will not receive automatic update notifications.

================================================================================
SETUP INSTRUCTIONS
================================================================================

FOR GUILD BANK CHARACTERS:
---------------------------
1. Log in with your guild bank character
2. Make sure the character is in your guild
3. Add "gbank" to the character's Public Note OR Officer Note
4. Type /reload to refresh the addon
5. Press ESC -> Options -> AddOns -> Ultimate Bank
6. Click the [-] icon to expand the Bank section
7. Tick "Enable for <character>" - that is the one setting that lets this
   character's bank be scanned and shared. (It is on by default, so usually
   there is nothing to do here. The other tick in that section, "Report
   contributions", is unrelated: it only controls the "Received X from Y"
   chat lines when you open donation mail, and leaving it off does NOT stop
   your bank being shared.)
8. Open your bank and then CLOSE it - the scan runs when the bank closes.
   The guild picks it up on the next 10-minute check-in, or straight away if
   you type /togbank share
9. Type /togbank roster - your bank character is listed with a four-digit
   number beside it (assigned automatically; nothing to type anywhere)
10. The addon will now automatically share this character's inventory!
11. Optional: write what this bank keeps beside the marker ("gbank herbs,
    potions") and it shows in the Bankers tab's Stores column

VIEW-ONLY BANK CHARACTERS (e.g. a raid bank):
---------------------------------------------
To make a bank character visible to everyone but NOT requestable (its items
show in inventory/search/tooltips, but guild members can't send requests for
them), add a view-only marker to its note alongside "gbank". For example, set
the Public/Officer Note to:  gbank viewonly
Also accepted: "gbank readonly", "gbank read-only", or the compact "gbankro".
Type /reload after changing the note.

THE SHOPPING-LIST CHARACTER ([GSL]):
------------------------------------
The character the guild sends gathered materials to. Put [GSL] in its PUBLIC
note (the same marker GuildShoppingList used). That character can edit the
shopping list, its name is shown on the Shopping List tab under "Send items
to", and it is treated as a view-only bank character: its bags, bank and mail
are shared with the guild, so the list can show what it already has. Its
player needs this version (1.7.0 or later) for that; open its bank and a
mailbox once so everything it holds is counted. Put gbank in the note as well
("[GSL] gbank") to make it an ordinary bank character people can order from.

FOR REGULAR GUILD MEMBERS:
---------------------------
1. Just install the addon - no configuration needed!
2. Click the minimap button to open the Guild Bank window
3. Type /togbank sync to manually request latest data from bank characters
4. The addon automatically syncs every 10 minutes

SISTER GUILDS (one bank across several guilds):
-----------------------------------------------
If your guild lists sister guilds in the Guild Roster addon (its own settings
say WHICH guilds are sisters -- and BOTH guilds' officers must list each other:
a guild that lists yours without your officer listing it back gets nothing from
you), an officer can open the bank to them: Options > Ultimate Bank >
Officer > "Sister-guild bank" (off by default; it syncs to the whole guild, and
the sister guild's officers tick it on their side too).
On, their bank characters appear on the Bankers tab, in the Banker column, in
tooltips and in the request dialog, each tagged with its guild's name in grey,
and their members can browse your bank characters and place orders with them
like your own members do. Orders and fills, bank contents, and who runs each
bank character travel between the guilds on their own (each guild's officers
say who runs their own bank characters). Three things to know:
- Bank contents are fetched from a sister-guild member who is online and runs
  a current Ultimate Bank. Until Guild Roster has seen someone from that guild online
  (its roster pull, or the /who it sends when you click), there is nobody to
  ask yet. Use the latest Guild Roster on both guilds' clients.
- A sister guild's bank character is recognised by the "gbank" mark in its
  PUBLIC note. Officer notes never leave a guild, so a bank character marked
  only in its officer note is invisible to the sister guild.
- The public notes reach a sister guild through the Guild Roster addon, from
  version 0.8.0. The member of each guild who SERVES its roster to the other
  needs that version or newer; until they have it, the sister guild's members
  see no bank characters from yours.
- /togbank ssync asks the sister guilds for their bank right now, instead of
  waiting for the next automatic sync. /togbank ssync <name> asks one sister
  guild member directly - the realm can be left off. Handy for troubleshooting.
- Each guild's officer settings stay its own: request limits, the shop, the
  discount and the "Sister-guild bank" switch are never changed by the other
  guild.
- If the sister-guild member you were getting the bank from logs off, the
  next online member of that guild is asked straight away, and the Bankers
  tab shows them offline.
- If your guilds share chat through GreenWall (optional), opening the Guild
  Bank window tells the other guilds, so their copy of your bank updates
  within seconds instead of on the next 10-minute cycle.

================================================================================
BASIC USAGE
================================================================================

OPENING THE INTERFACE:
  Click the minimap button (shift-click it for the options, or right-click
  it for a menu of Settings, Requests and Log).
    Opens the Guild Bank window: every bank character's items as ONE
    sortable list, with Browse, Bankers, Requests, Log and Shopping List
    tabs (plus List Setup for whoever edits the shopping list, and Shop for
    a guild bank that sells). The ? beside Close explains each tab.
  /togbank
    The same as the minimap button: opens the Guild Bank window.
  /togbank legacy
    Opens the old Inventory window, a tab per bank character, while it lasts.

SEARCHING FOR ITEMS:
  Type in the search box across the top of the Browse tab; every word you
  type has to appear somewhere in the row, and accents don't matter
  ("Helena" finds the accented spelling too). Narrow further with the filters
  beside it (bank, type, subtype, slot, quality, level range, usable by me);
  Clear puts them all back. Click a column heading to sort by it. The Banker
  column says which bank character holds the item, with a dot for that bank's
  status (green current, red behind, yellow an update on its way).

REQUESTING ITEMS:
  Click an item's row to open the request dialog, choose how many, and send
  the request. It travels to the guild through the addon - you do not mail
  or whisper anyone - and shows on the bank character's Requests tab, the
  next time they are online if they are not now. They mail the items to you.

  Shift-click an item (a row here, or an item in the Inventory or Search
  windows) to put its link in your chat box - or the auction house search
  box, or a macro you are editing - and Ctrl-click to preview it in the
  dressing room: the same keys as everywhere else in the game, and your own
  "chat link" and "dress up" key bindings apply.

  NOTE: Guild officers can configure maximum request limits to ensure fair
  distribution of resources. If a percentage limit is set, you may not be
  able to request the full available quantity. The interface will show the
  maximum allowed amount (e.g., "Available: 100 (max 50% = 50)"). Your own
  open orders of that item count towards it.

FULFILLING ORDERS (bank characters):
  Open the Guild Bank window's Requests tab (clicking the mail frame's Send
  Mail tab opens it for you) and click "Fulfill" on an order. The button does
  the right thing for wherever you are standing:

  - At your BANK: each click pulls out what the order still needs. If the
    stack is bigger than the order, the spare is split straight back into
    the bank. If your bags are full, the click swaps a stack no open order
    needs into the bank to make room (never your hearthstone). No free bank
    slot, and nothing left to collect, are each reported rather than failing
    quietly.
  - At a MAILBOX: each click attaches the items to the mail, splitting
    stacks as needed; the recipient is filled in for you. Click Fulfill on
    several of one person's orders and each is added to the same mail (up
    to 12 attachments), then Send once - every order on it is marked filled.
    The envelope (Fulfill Oldest) does this on its own: the oldest order
    and that person's other orders you can fill from your bags go out as
    one mail - including ones that need a stack split. One click does every
    split it has bag slots for, oldest order first (any order it had no slot
    for waits for the next mail, and chat says so), the next attaches
    everything, the last sends.
    An order that fits in one stack is always mailed as ONE stack: if your
    bags hold, say, a 5 and a 2 for an order of 7, the 2 is moved onto the 5
    first, saving the extra 30c postage.
  - ANYWHERE ELSE, for an in-person trade: an order that needs a stack split
    keeps its Fulfill button active. Click it to split off exactly the
    amount ordered, trade it to the requester, then record the trade with
    Mark hand-off.

  The game never lets you have the bank and a mailbox open at once, so the
  normal flow is: collect at the bank, walk to the mailbox, keep clicking.
  At the mailbox, the Mailbox window's Take Needed button pulls what your
  open orders are still short of out of the mail first.

  After you close the mailbox, the bottom bar of every window tells you
  whether that update has reached the guild yet: red until it has been sent
  to someone, amber once it has, green when a guildmate confirms - stay
  online while it is red. Starting the logout countdown while it is red
  gives you a chat warning.

FINDING A REQUEST:
  The Requests tab has ONE search box beside the Requester and Bank
  dropdowns. Type part of a name, an item, a date, a quantity (such as 3x),
  a status word (open, fulfilled, cancelled) or a sister guild's name;
  every word you type must appear somewhere in what the row shows, and it
  narrows on top of the dropdowns. The X in the box clears it. A cancelled
  request's date glows gently - mouse over it for the reason.

  If you play more than one character, the Requester dropdown has
  "(N) My characters" at the top: it lists the requests of all your
  characters together. Once you pick it, the Requests tab opens that way on
  every character until you pick a single requester again. A character is
  added the first time it logs in with Ultimate Bank installed.

MANUAL SYNC:
  /togbank sync
    Manually requests the latest inventory data from all online guild
    members who have the addon installed.
  /togbank ssync [<name>]
    Asks the sister guilds for their bank contents and requests now. With a
    name (realm optional), asks that sister guild member directly.

SHARING YOUR DATA:
  /togbank share
    Manually announces your bank character's current version to the guild.
    Anyone holding an older copy asks you for it straight away. This happens
    automatically every 10 minutes and whenever you open the Inventory window;
    run it yourself right after a bank visit if you want the guild to see it
    sooner. Hiding or showing an item announces itself the moment it is done.
    On a bank character the circling-arrows button beside the settings gear
    at the bottom of the Guild Bank window does the same with one click.

WHO RUNS EACH BANK CHARACTER (officers):
  Right-click a row on the Bankers tab and type a name - guildmates' names
  complete as you type, as in the mail window - or anything at all, such as
  "shared account". It shows for the whole guild when anyone mouses over that
  bank character. Each guild's officers set it for their own bank characters;
  a sister guild's entries are shown, never overwritten.

HIDING ITEMS FROM THE GUILD (bank characters):
  On your own bank's rows - your tab of the old Inventory window, or your
  bank on the Browse tab - right-click an item to hide it. It stays in your
  list greyed out with a red mark; to everyone else it is as if you do not
  have it. Right-click it again to show it. To hide every soulbound item at
  once, tick "Hide soulbound items from the guild" in the Bank settings.
  To the bank log, hiding looks like a withdrawal and showing like a deposit.

THE SHOP TAB (guild banks that SELL items):
  Off unless an officer turns it on - "Shop", in the Shop section of the
  Officer settings. Most guild banks are not shops; off, nothing changes. On,
  the Guild Bank window gains a Shop tab: the bank's items with an "Est."
  column showing what each is worth as an ESTIMATE from your price sources
  (type /itemdb to choose them and scan the auction house), and a hover that
  says where the number came from and how old it is. Every figure is an
  estimate - the bank character sets the real price when the order is
  filled. The whole guild sees the same tab within seconds of the switch.
  Officers: untick "Shop ordering open" in the Shop section of the Officer
  settings and nobody can place an order until an officer ticks it
  again - a stocktake, a pricing mistake, nobody around to fill orders.
  Anyone who clicks an item is told the guild bank is not taking orders
  right now. "Shop discount" beside it takes a percentage off every
  estimate on the Shop tab: set 50 and every item shows at half its market
  estimate, the hover says what it was taken from, and the tab's status
  line reads "50% OFF". The bank character still sets the real price when
  an order is filled.
  To take ONE item off the shop list, Ctrl+right-click its row: it stays in
  the list marked "(not for sale)" so everyone can see the bank holds it,
  but a click on it says an officer has taken it off the shop list instead
  of opening a request. Ctrl+right-click again to put it back on sale.

DONATION POINTS:
  What you mail to a bank character earns points. The bank character's
  addon values it the moment it takes it out of the mail - a cautious figure
  from its price sources (the lowest current listing or the historical
  price, never a spike) and never less than a vendor would pay - at a rate
  an officer sets ("Donation points per gold", in the Donations and pricing
  section of the Officer settings; 1 by default). Gold mailed in counts too. The value is written
  down once and never changes, however the market moves afterwards. Points
  are a record for the whole guild: /togbank donations prints the board in
  chat, and /togbank donations window opens the Donations window - the same
  board for everyone, with your own balance on its status line. Officers can
  correct a balance with /togbank donations adjust <name> <points> <reason>
  - the reason is kept with the entry. Points are a record, not a currency:
  nothing spends them yet. Scores from before this version carry forward.

THE GUILD PRICE LIST (one set of prices for everyone):
  Left alone, every client prices from its own price addons, so two bank
  characters can value the same donation differently and the estimate you
  see in the shop depends on what you have installed. An officer can name
  a "Price authority" (in the Donations and pricing section of the Officer
  settings): that character's price sources become the guild's price list,
  sent to everyone in the guild and kept on each client between sessions.
  Donations are then credited from it wherever they arrive, the Shop tab
  and the request dialog show its figures, and the hover says so - "guild
  list (Name), min buyout, 3h old". An item the list does not know falls
  back to your own sources; anything below what a vendor pays is still
  valued at the vendor price. The list refreshes when the authority's price
  data changes (at most hourly otherwise) and the Shop tab's status line
  names whose list you are looking at and how old it is. While the
  authority is offline everyone keeps the last list they received. Blank
  the field and each client prices on its own again.

THE GUILD SHOPPING LIST:
  The Shopping List tab shows what the guild wants crafted or gathered, how
  many the guild bank already holds, and how many are still needed; the +
  in front of a crafted item shows the reagents the rest of it takes.
  Underneath is every reagent the whole list takes - Needed, what the guild
  Bank holds, what the GSL character already has, what You hold (bags and
  bank; on the GSL character itself, the same bags, bank and mail as the GSL
  column), and what the GSL character is still Missing - which is what the
  guild still has to send them.
  The GSL character (the one with [GSL] in their public note) is treated
  like a bank character: their bags, bank and mail are shared with the
  guild, and they show on the Bankers tab as a view-only bank. Put gbank in
  the note as well to make them an ordinary, orderable bank character too. Click a row in
  either view to request that item from the bank character holding the most
  of it - the same request window and limits as the Browse tab.
  The guild master, officers and a member with [GSL] in their public note
  also get a List Setup tab. The box at the top is what is on the list now:
  - and + change a count, the red x takes it off, and a click on a crafted
  item (the + in front of it) shows the reagents it takes. Under it, search
  any recipe or any item by name - items stay searchable whichever
  profession is picked - left-click a result to add it (or set its count)
  at the "How many" number, right-click to take it off. List Setup also sets
  the dates the guild is gathering for.
  The Shopping List tab's "Send items to" line names the guild's [GSL]
  character, online first: mail what you gather for the list to them. On the
  Shopping List tab, a Still
  needed number above zero gently pulses, and so does the bottom line while
  it shows the gather dates. Changes reach everyone online at
  once and anyone offline when they next log in.
  The Reagent Tracker (the Tracker button on the Shopping List tab, or
  /togbank tracker) is a small window of the reagents still to gather that
  stays up while you play and updates as you loot. Escape leaves it open.

  COMING FROM GUILDSHOPPINGLIST: Ultimate Bank replaces it. The guild's list and
  gather dates are copied across automatically, once, the first time the
  guild master, an officer or the [GSL] member logs in with BOTH addons
  enabled - the copy can only read GuildShoppingList's list while that addon
  is turned on. Anything it cannot match to a recipe or item is named in
  chat so it can be added by hand. After that login, GuildShoppingList can
  be removed.

THE BANK LOG:
  The Log tab shows what has moved in and out of the guild bank, newest
  first: deposits and withdrawals as each bank character publishes, money,
  and every request as it is placed, mailed, handed over, cancelled or
  reopened - with who was on each side where the addon can tell. A mailed
  donation is logged as a deposit, naming the sender, when the bank character
  takes it out of the mail. Type a name, an item or an action in the search
  box, or narrow by date with Since and Until. Only the most recent entries
  are kept here; if you run Ultimate Tools, its Logs > Guild Bank tab keeps the
  long history automatically.

================================================================================
COMMAND REFERENCE
================================================================================

BASIC COMMANDS:
---------------
/togbank
  Opens the Guild Bank window, the same as the minimap button

/togbank help
  Displays help information and command list

/togbank version
  Shows your current Ultimate Bank version

/togbank sync
  Manually sync to receive latest data from online users
  (Automatic sync happens every 10 minutes)

/togbank ssync [<name>]
  Sync with the sister guilds now; with a name (realm optional), ask that
  sister guild member

/togbank tracker
  Open or close the Reagent Tracker: the shopping list's reagents to gather,
  in a small window that stays up while you play

/togbank share
  Manually announce your bank character's current version to the guild.
  Anyone holding an older copy requests it from you straight away.
  (Automatic every 10 minutes, and whenever you open the Inventory window)

Minimap button (click)
  Opens the Guild Bank window: every banker's items as ONE sortable list
  instead of a tab per character. Filters across the top (search, bank, type,
  subtype, slot, quality, level range, usable by me) narrow the rows as you
  change them; click a row to request it. The Bankers tab lists each bank
  character with their status, when they last published, and what they hold;
  click one to see just that bank. Also reachable from the Browse button on
  the old Inventory window. Shift-click the minimap button for the options.

Minimap button (right-click)
  A menu: Settings opens the options; Requests and Log open the Guild Bank
  window on that tab.

/togbank legacy
  Opens the old Inventory window (a tab per bank character), while it lasts.

/togbank mailbox
  Opens the Mailbox window while you are at a mailbox. It opens by itself for
  bank characters (switch that off under Settings > General if you prefer, or
  tick the box under it to have it open on your other characters too).
  Every mail in your inbox is a row - icon, subject, how many
  attachments, sender, days left - with items a pending request needs marked
  in green. The clicks are the game's own: click a mail to open it and see
  what is on it, click an item to take it into your bags, shift-click (or
  right-click the mail) to take everything on it; the envelope at the right of
  a mail row returns that mail to its sender. Filter the rows by item,
  sender or subject;
  Take Needed collects what your open orders are short of; Take Shown collects
  everything the filter left, one after another. Cash-on-delivery mail is
  marked and left for the normal mail frame.

/togbank donations
  Prints the donation points board (top ten) and your own balance.
  /togbank donations window opens the Donations window (the board as a
  list); /togbank donations <name> shows one member's balance; /togbank
  donations log [<name>] lists the entries your own bank character wrote,
  newest first, with where each value came from; officers correct a balance with
  /togbank donations adjust <name> <points> <reason> (a minus removes points;
  the reason is required and kept).

/togbank reset
  Clears this guild's stored Ultimate Bank data on your own client; it
  re-syncs from your guild afterwards (the same as /togbank wipe)


EXPERT COMMANDS:
----------------
These commands are for advanced users and guild officers. Commands are
listed alphabetically for easy reference.

/togbank compact
  Manually runs database compaction to prune old requests and log entries

/togbank debuglog [N] [filter]
  Exports the last N debug log entries (default 500), optionally only those
  containing a keyword
  Example: /togbank debuglog 100 MAIL
  Example: /togbank debuglog MAIL
  Example: /togbank debuglog 1000

/togbank debuglogclear
  Clears all persistent debug log entries

/togbank debuglogstats
  Shows statistics about the persistent debug log including entry count,
  date range, and retention settings

/togbank debugtab
  Creates a dedicated chat tab called "Ultimate Bank Debug" for debug output
  This keeps debug messages separate from your main chat tabs
  After creating the tab once, use /togbank debug to enable debug logging
  All debug output will automatically go to the debug tab

/togbank debugtabremove
  Removes the Ultimate Bank Debug chat tab

/togbank roster
  Lists the guild's bank characters as read from your guild notes, with the
  permanent four-digit number each one has been given and the version of that
  numbering. The numbers are assigned automatically by any account that owns
  a bank character - the first time it logs in on this version, or the first
  time a new bank character's bank is scanned - and are the same on everyone's
  screen. A number is for life: a bank character that leaves and comes back
  keeps it. If a bank character shows "----" its number has not reached you
  yet, which resolves the next time any updated guildmate's check-in is heard.
  On a fresh install the first sync learns the numbers and the second sync
  uses them.

/togbank wipe
  Clears this guild's stored Ultimate Bank data on your own client (the same
  as /togbank reset)

/togbank dev wipeall
  Clears the stored data of EVERY online guild member running the addon, not
  just yours. A diagnostic command for officers.
  WARNING: This affects everyone - use with caution!

/togbank wipeframes
  Forgets every saved window position and size. Open windows are recentred
  at once; sizes go back to default on the next /reload. For a window that is
  simply off screen, "Recenter All Windows" under Settings > Appearance moves
  every window to the middle without touching sizes.

/togbank helpreset
  Forgets which help (?) icons you have hovered, so they pulse again until
  you hover them


DEBUG COMMANDS:
---------------
/togbank debug
  Toggles debug mode on/off for troubleshooting
  Shows detailed information about addon operations
  Setting persists across reloads and is saved to your addon settings
  TIP: Use /togbank debugtab first to create a dedicated debug chat tab

================================================================================
BAG ADDON COMPATIBILITY (v1.3.2+)
================================================================================

The "Highlight needed items" option (available to bank characters on the
Requests tab) greys out everything in your bags and bank that no open order
needs, so the items to send stand out. With no open orders at all, everything
is greyed. For items with a random suffix, only the exact variant ordered stays
lit. The setting is remembered between sessions. It works with the default
Blizzard bags (on WoW Forever that includes the Combined Backpack and the bank
tabs, and it follows you as you switch bank tabs) and with the three most
common bag replacements, but the VISUAL DIFFERS depending on which one you
use -- this is a limitation of what each addon lets other addons change, not a
bug.

SUPPORTED BAG ADDONS:
---------------------

  Default Blizzard bags
      Items you do NOT need are dimmed. Needed items stay full colour.

  Bagnon
      Uses Bagnon's own search highlighting. Items you do not need are
      dimmed; needed items stay lit.
      NOTE: limited to the first 20 distinct items. With more open orders
      than that, only the first 20 are highlighted.

  ElvUI
      Items you do NOT need are dimmed, using ElvUI's own shading so it
      looks native. Covers both the bag and the bank window. Unticking the
      box restores everything to normal, and ElvUI's own search box keeps
      working normally while highlighting is on.

  Baganator
      Needed items get a GOLD MARKER in the top-left corner of the icon.
      Nothing is dimmed. Baganator only allows other addons to add corner
      markers, so this is the one form available there.
      You can move or remove the marker from Baganator's own customise
      window, where it is listed as "Ultimate Bank: needed for an order".

RUNNING MORE THAN ONE:
----------------------
Bag addons are checked in this order: ElvUI, Baganator, Bagnon, then the
default bags. The first one actually drawing your bags wins.

If you run Bagnon underneath ElvUI with ElvUI's own bag replacement turned
OFF, highlighting correctly falls through to Bagnon -- ElvUI is only used
when it is genuinely the addon drawing your bags.

TROUBLESHOOTING:
----------------
If the checkbox does nothing:
- Confirm your character is a bank character (its guild note contains
  "gbank"); the option is only offered to bank characters.
- Look at your bags with the Requests tab's bank filter on this character:
  the orders shown there are the ones highlighting follows. With none open,
  every item should be greyed.
- Enable /togbank debug and look for REQUESTS category messages -- the
  addon logs which bag addon it detected and chose.

================================================================================
HOW SYNCING WORKS (v1.4.0+)
================================================================================

Bank contents are sent as compact numbers rather than as item links. Each item
travels as its ID plus a count and a couple of small numbers, and YOUR client
rebuilds the item from that - so nothing is transmitted that your game already
knows. Measured on a live guild across 227 items: 19,740 bytes of the old
format against 2,873 of the new, an 85% reduction.

HOW IT WORKS (v1.4.1):
----------------------
1. A bank character's contents are scanned when you CLOSE the bank window. If
   anything changed since the last scan they get a new VERSION STAMP; if
   nothing changed, nothing is stamped and nothing is sent. The stamp carries
   the time it was published, so any two copies can be compared at a glance.
2. Every bank character has a permanent four-digit NUMBER (see /togbank
   roster), so the guild-wide check-in - sent at login, every 10 minutes,
   whenever you open the Inventory window or type /togbank share, and after a
   hide/show on your bank - is just "number + version" per bank, a few hundred
   bytes. (Closing the bank scans and stamps; the next check-in carries it.)
3. Anyone who hears a check-in and holds a NEWER version of one of those banks
   replies with a single short message naming the bank numbers they can
   improve. And a check-in from a bank character announcing a new version is
   itself an offer: everyone behind on it asks straight away, within seconds.
4. Before asking for the data, the addon asks a few of those who offered which
   version they hold, and takes the newest - from the bank character itself
   when it answers. The request names that exact version.
5. The two clients agree the transfer privately and the contents are sent to
   the member who asked, not to the whole guild. Downloads from different
   guildmates run at the same time; a player sends to three at a time and
   tells anyone else their place in the queue - nobody is refused.
6. The short back-and-forth that sets a transfer up travels on a fast lane of
   its own, separate from the bulk data, so it is answered even while the
   other player is busy sending to someone else.

The version stamp is produced ONCE, by the bank character that did the scan,
and is carried unchanged by everyone else. Nobody else recalculates it. This is
what stops members overwriting each other's copies with stale data, and it is
why simply looking at a bank no longer generates guild traffic.

BANK STATUS:
------------
On the Bankers tab each bank character's Status column says whether your copy
is current; in the old Inventory window the same thing is the tab's colour.
Hover it for who said what:
- CURRENT (yellow tab): your copy is the newest anyone who can supply it has
  mentioned.
- OLD FORMAT (red tab, "predates the current format"): that bank has not been
  scanned since its owner updated. It stays so until they open and close
  their bank once.
- BEHIND (red tab, "a newer copy was published"): someone has a newer version
  than you and it is being fetched. It goes Current the moment it arrives.
- NEWER COPY UNREACHABLE (grey): the only newer copy is held by a guildmate
  whose addon is too old to send it. It goes Behind as soon as someone on
  the current version has it.
- NOT PUBLISHED YET (yellow): your OWN bank, read but not yet sent to the
  guild -- the addon waits a moment for the guild to answer first (the
  bottom bar counts it down). It goes Current once it has gone out.
- NO DATA (grey): nobody online has published that bank yet.
Only someone who can actually supply a newer copy can turn a bank red; a
claim from a guildmate on an older version is ignored. Your OWN bank can go
red on one computer only when a shared account has published a newer copy
from another - hover it, it tells you what to open.

BENEFITS:
---------
- 85% less data than the previous format (measured, not estimated)
- Check-ins and offers a fraction of their former size
- No transfer at all when nothing has changed
- A bank character's update reaches everyone online within seconds
- Bulk transfers go privately to whoever asked, keeping guild chat clear
- Fully automatic - no configuration required
- Persistent debug logging for troubleshooting

MONITORING SYNC:
----------------
Syncing runs automatically in the background. If you suspect issues, enable
debug logging with /togbank debug (optionally /togbank debugtab first to direct
output to a separate chat tab) and watch for DELTA / SYNC / COMMS category
messages. Use /togbank debuglog to export a recent slice of the persistent log
for bug reports.

SYNC PAUSES WHILE YOU ARE IN A RAID GROUP. Nothing is sent or received until
you leave, so raid addons keep the chat channel to themselves. You are told
once in chat when it pauses, and every window's status bar reads "Sync paused:
in a raid group" for as long as it lasts. It resumes on its own when you leave.
To keep syncing in raids anyway, tick "Keep syncing in a raid group" under
Settings > General (off by default).

COMPATIBILITY:
--------------
IMPORTANT: v1.4.0 changed the format bank data is sent in, and it is NOT
backwards compatible.

- v1.4.0+ clients exchange bank data with each other normally.
- Bank data from a pre-v1.4.0 client CANNOT be read. It is ignored rather than
  misread, so nothing is corrupted - but you will not see that character's bank
  contents until they update.
- When a BANK character is on an older version, the addon tells you by name and
  asks you to have them update. It says this once per character per session.
- Everything else - orders, requests, the roster - continues to work across
  versions.

The practical effect during a rollout: whoever updates first sees less bank
data, not more, until their bank characters follow. The addon names exactly who
to chase.

v1.4.1 changed the check-in and offer messages again. A v1.4.0 client cannot
read them and simply stops hearing offers from anyone who has updated - nothing
breaks for them, they just stop getting newer copies until they update. After
updating, open and close each bank character's bank once, so its contents are
published with a version stamp - until then that bank's tab is red for
everyone. The first bank account to do that (or simply to log in, if it already
scanned on v1.4.0) numbers EVERY bank character in the guild in one go, and
everyone else picks the list up automatically from the next check-in they hear.

v1.5.0 changed how bank contents are handed over (only what changed travels,
checked against the bank character's own fingerprint). Bank contents no longer
travel between v1.5.0 and older clients in either direction: a guildmate still
on v1.4.1 stops receiving bank contents from anyone who has updated and is not
asked for theirs. Nothing breaks for them - requests, the roster and everything
else still work across versions - they simply stop seeing current bank
contents until they update, and a banker sees their requests marked with the
old version number. After updating, bank characters: open and close your bank
once so its contents are published in the new form. EVERYONE IN THE GUILD
SHOULD UPDATE.

v1.6.0 moved the hand-over onto the shared DeltaSync library. A v1.5.1 client
and a v1.6.0 client no longer exchange bank contents in either direction; a
bank character scanned on the older client keeps showing you the last copy
you received until its owner updates. Requests, orders, settings, donation
points and the price list still cross. Update the whole guild together, and
update DeltaSync with it - this version needs its latest release and says so
once in chat if yours is out of date. The sister-guild bank also needs the
latest Guild Roster on both guilds' clients.

v1.7.0 changes nothing about how bank contents travel: it and v1.6.x exchange
bank contents, requests and settings as before. A guildmate on v1.6.x does not
see the Shopping List, and does not receive the [GSL] character's stock (to
that version it is not a bank character). The [GSL] character's own player
needs v1.7.0 for its bags, bank and mail to be shared at all. ProfessionDB is
a new required addon; the CurseForge app installs it.

DEBUG LOGGING:
--------------
v0.8.0 introduces persistent debug logging:
- Debug messages saved to SavedVariables
- Survives reloads and logout
- Use /togbank debuglog to export recent logs
- Use /togbank debuglogstats to see log statistics
- Use /togbank debuglogclear to clear old logs
- Use /togbank debugtab to create dedicated chat tab for debug output

================================================================================
TROUBLESHOOTING
================================================================================

PROBLEM: I don't see any guild bank data
SOLUTION:
  - Make sure at least one guild member with bank data is online and has
    the addon installed
  - Try typing /togbank sync to manually request data
  - Verify bank characters have "gbank" in their note and "Enable for
    <character>" ticked in their Bank settings

PROBLEM: Data seems outdated
SOLUTION:
  - Type /togbank sync to request fresh data
  - Bank characters need to open their bank for the addon to scan it
  - Data is automatically synced every 10 minutes when players are online

PROBLEM: A bank reads Behind / Old format on the Bankers tab (a red tab in
         the Inventory window)
SOLUTION:
  - Hover it: it says which it is, and who said so.
  - "Old format" / "predates the current format": that bank character has not
    opened their bank since updating. Ask them to open and close it once.
  - "Behind" / "a newer copy was published": it is already being fetched; it
    goes Current when it lands. If it stays red for more than a few minutes,
    type /togbank sync.
  - "Newer copy unreachable": the only newer copy is on a guildmate whose
    addon is too old to send it. Ask them to update.

PROBLEM: My bank character's own counts look doubled
SOLUTION:
  - Fixed in v1.5.0: the first login on this version repairs it and says so
    in chat. If it persists, /togbank dev sources <banker> <item> shows every
    copy the addon holds for that item - paste that into a bug report.

PROBLEM: /togbank roster shows "----" instead of a number
SOLUTION:
  - The numbering has not reached you yet. It arrives with the next check-in
    from any updated guildmate; /togbank sync asks for it now.
  - If EVERY bank character shows "----", no bank account has logged in or
    scanned on this version yet - nothing can be numbered until one does.

PROBLEM: Delta sync not working
SOLUTION:
  - Make sure other guild members are online with a recent version of the addon
  - Try /togbank sync to manually request fresh data
  - If issues persist, /togbank wipe and re-sync from scratch

PROBLEM: Getting error messages about delta failures
SOLUTION:
  - The addon automatically falls back to full sync on errors
  - Enable debug mode with /togbank debug to see detailed error information
  - For easier debugging, use /togbank debugtab to create a separate chat tab
    for debug output (keeps your General tab clean)
  - Use /togbank debuglog 500 to export the recent log for a bug report

PROBLEM: Debug output cluttering my chat
SOLUTION:
  - Use /togbank debugtab to create a dedicated "Ultimate Bank Debug" chat tab
  - All debug messages will go there instead of your main chat
  - This is a one-time setup - the tab persists across sessions
  - Use /togbank debugtabremove to remove the debug tab if needed

PROBLEM: Addon seems to be using too much memory
SOLUTION:
  - Type /togbank compact to clean up old request logs
  - Consider resetting with /togbank reset if database is very large
  - Close and reopen WoW to free up memory

PROBLEM: Bank character's inventory not updating
SOLUTION:
  - Make sure "Enable for <character>" is ticked in the Bank section of the
    addon settings (it is on by default). This is the only setting that stops
    a scan; "Report contributions" is unrelated to sharing.
  - Open the bank and then CLOSE it - the scan runs on close, not on open
  - Type /reload after making configuration changes
  - Verify "gbank" is in the character's public or officer note
  - If the character's own tab is red, hover it: on a shared account played
    from several computers, this one may be behind and will not publish until
    you have opened both the bank and the mailbox on it

PROBLEM: Can't request items
SOLUTION:
  - The bank character may be view-only (its note says viewonly, readonly or
    gbankro): its items can be seen but not requested
  - If your guild runs a shop, an officer may have closed shop ordering or
    taken that item off sale; the request dialog says which
  - The officers' request limit may already be used up by your own open
    orders of that item; the request dialog shows how many you have on order

================================================================================
ADVANCED CONFIGURATION
================================================================================

OPTIONS PANEL:
  Press ESC -> Options -> AddOns -> Ultimate Bank (or shift-click the
  minimap button)

  Available settings:
  - General: minimap button, hide in combat, "Window and Text Size" (the
    accessibility slider: 80% to 200%, it enlarges the writing, the icons
    and the row height of every Ultimate Bank window together, saved for this
    character and restored at login), network status on the status bar,
    how much the addon says in chat (with separate mutes for sync progress
    and for warnings), a sound when an order is filled, the /bank and /gbank
    shortcuts, "Keep
    syncing in a raid group" (off by default), "Open the Mailbox window
    at a mailbox" (on by default; untick it if you would rather open the
    window yourself with /togbank mailbox or the mail frame's button) and
    "Mailbox window on non-bank characters" (off by default; the window
    opens by itself only on bank characters until you tick this) and
    "Show bank stock in item tooltips" (on by default; untick it to stop
    item tooltips listing which bank characters hold the item)
  - Appearance: how see-through each window is, "Reset All Windows to
    Solid", "Recenter All Windows" (for a window lost off screen), "Close
    windows with Escape" (on by default) and "Pulsing glow on cancelled
    requests" (on by default)
  - Bank (bank characters only): "Enable for <character>" - the one switch
    that governs whether this bank is scanned and shared - "Report
    contributions" (the "Received X from Y" chat lines), "Enable donations"
    (the Donation window at the mailbox for each gift; off by default),
    "Hide soulbound items from the guild", and a button to reset this
    character's data
  - Debug: persistent logging and the debug categories (tick LOG to watch
    the bank log being written)
  - (OFFICERS ONLY) Officer tab, in sections:
    Request Settings - "Maximum Request Amount", "Archive Threshold (days)"
    (when old requests move to the Archive tab) and "Auto-Cancel Stale
    Requests (days)".
    Shop - "Shop" (turns the Shop tab on for a guild bank that sells; off by
    default), "Shop ordering open" (the shop's open/closed sign) and "Shop
    discount" (a percentage off every estimate on the Shop tab).
    Donations and pricing - "Donation points per gold" (what a donation
    earns; 1 by default) and "Price authority" (the character whose price
    sources become the guild's one price list; blank for none).
    Sister guilds - "Sister-guild bank" (opens this bank to the guilds
    listed as sisters in Guild Roster; off by default, and both guilds'
    officers must switch it on).
    Guild Help Notes - your own text appended to each window's ? tooltip. Custom cancel
    reasons are on the Requests tab's own Settings sub-tab. Every officer
    setting knows which change is newest, so a bank character who logs in
    holding old values cannot undo yours.

WINDOW TRANSPARENCY:
--------------------------------------
The "Appearance" tab has an opacity slider for every window - Guild Bank,
Mailbox, Inventory, Search, Requests, Donations, the Mail viewer and the
Reagent Tracker - so you
can fade the ones you leave open and keep the rest solid.

Only the window frame fades. Item icons, stack counts and text stay fully
readable at any setting, and a window you have made transparent still drags
and closes normally. Changes apply immediately to a window that is already
open, and "Reset All Windows to Solid" puts everything back to 100%.

The setting is shared by all your characters, unlike window positions, which
stay per-character.

GUILD REQUEST LIMITS (OFFICERS ONLY):
--------------------------------------
Guild officers can configure maximum request amounts to ensure fair
distribution of limited resources. This feature is only available to
characters with officer note viewing permissions.

To configure request limits:
1. Press ESC -> Options -> AddOns -> Ultimate Bank
2. Click the "Officer" section (only visible to officers)
3. Adjust the "Maximum Request Amount" slider (1 to 100, a percentage)
4. Changes automatically sync to all guild members

How it works:
- Setting determines the maximum percentage of a bank character's stock of
  an item that one member can have on order
- Example: If set to 50% and there are 100 items available, members can
  request up to 50 items maximum
- A member's open orders count: someone with 30 on order can ask for 20
  more, not another 50. Once an order is mailed or cancelled, it stops
  counting
- The limit applies however the order is placed - the request dialog, or
  another addon's request button (such as Ultimate Profession Master's [Bank])
- Single items (gear, weapons) are protected - members can always request
  at least 1 if available, regardless of percentage
- The setting syncs guild-wide, so all members use the same limits
- Changes take effect immediately for all online guild members, and a
  member who was offline gets the new limit the moment they log in, as
  long as a bank character or officer is online to hand it over

Common use cases:
- Set to 50% during raid prep to share limited consumables fairly
- Set to 33% when multiple members need the same rare materials
- Set to 100% (default) for unrestricted requests
- Adjust dynamically based on guild inventory levels

Request interface behavior:
- Slider maximum is automatically capped at the configured percentage
- Status text shows: "Available: 100 (max 50% = 50)", or with orders of
  your own open: "Available: 100 (max 50%, 30 already on order: 20 more)"
- Validation message if over limit: "Reduced to max allowed: 50 items
  (50% of 100 available)"

================================================================================
SUPPORT & FEEDBACK
================================================================================

Found a bug? Have a suggestion? We'd love to hear from you!

Discord is the only place bug reports and feature requests are tracked;
reports left as CurseForge comments or elsewhere are likely to be missed.

  Join the Discord: https://discord.com/invite/bY2R5TmBSz

When reporting bugs, please include:
1. Your Ultimate Bank version (/togbank version)
2. Steps to reproduce the problem
3. Any error messages, and the output of /togbank debuglog
4. Which game version you play (Classic Era, The Burning Crusade, Mists of
   Pandaria Classic or WoW Forever)
5. Which bag addon you use, if any (Bagnon, Baganator, ElvUI or the
   default bags)

================================================================================
CHANGELOG HIGHLIGHTS
================================================================================

Version 1.12.1:
---------------
CHANGES:
- Every search box ignores accents: "Helena" finds the accented spelling
- The Mailbox and Search windows' filters match every word anywhere, in any
  order, like the other search boxes

COMPATIBILITY: v1.12.1 works with v1.12.0 and v1.11.x. Nothing it sends
between players changed.

Version 1.12.0:
---------------
NEW FEATURES:
- Right-click the minimap button for a menu of Settings, Requests and Log

COMPATIBILITY: v1.12.0 works with v1.11.x. Nothing it sends between players
changed.

Version 1.11.1:
---------------
BUG FIXES:
- Clearing every guildmate's data (/togbank dev wipeall) is an officer's
  command only, and is obeyed only from your own guild's GM or an officer
- /togbank debuglog [N] [filter] shows only the lines containing the filter
- The Archive tab's tooltip says it holds requests by age, open ones included

CHANGES:
- Removed /togbank dev forcedelta and forcefull, which changed nothing

COMPATIBILITY: v1.11.1 works with v1.11.0 and v1.10.x. A guildmate on an
older version still obeys a wipe from anyone until they update.

Version 1.11.0:
---------------
CHANGES:
- TOG Bank is now Ultimate Bank: every window, tooltip, chat message, the
  settings page and the AddOns list carry the new name and icon. Saved data,
  settings, the minimap button position and /togbank are unchanged

COMPATIBILITY: v1.11.0 works with v1.10.x. Nothing it sends between players
changed.

Version 1.10.1:
---------------
BUG FIXES:
- An order that fits in one stack is mailed as one stack: a 5 and a 2 for an
  order of 7 are combined first instead of going as two attachments

COMPATIBILITY: v1.10.1 works with v1.10.0 and v1.9.x. Nothing it sends between
players changed.

Version 1.10.0:
---------------
NEW FEATURES:
- Away from a mailbox, an order that needs a stack split keeps its Fulfill
  button active: it splits off the exact amount for an in-person trade

CHANGES:
- The P2P part of the delta sync statistics counts again (asks sent, asks
  not delivered and why, offers sent); needs DeltaSync 4.7.0 or later

BUG FIXES:
- Fulfill Oldest splits what your free bag slots allow instead of giving up
  silently, and says in chat what waits for the next mail
- Splitting a stack with no free bag slot now says why nothing happened
- The status bar keeps the "what to do next" message after a split

COMPATIBILITY: v1.10.0 works with v1.9.x. Nothing it sends between players
changed.

Version 1.9.1:
--------------
CHANGES:
- A request sync you start yourself says when it did not finish
  ("incomplete", "failed" or "timed out") instead of "Requests synced."

BUG FIXES:
- Order details are only accepted from guild members, and only for orders
  TOG Bank asked about
- An order can no longer be taken over by another player, or marked filled
  by its requester sending it again (cancelling your own order still works)
- Long or overlapping order lists from several banks are fetched in full
- No more "action blocked" errors from pressing keys in combat with the
  Requests window open, or opening a TOG Bank window in combat
- Leftover filter tooltips and status-bar layout no longer carry over into
  other addons' windows

COMPATIBILITY: v1.9.1 works with v1.9.0 and v1.8.x. Order lists it sends
carry one extra marker at the end, which older versions read past.

Version 1.9.0:
--------------
NEW FEATURES:
- "My characters" in the Requests tab's Requester list: see the requests of
  all your characters together, on whichever one you are logged in as

CHANGES:
- The Requests search box matches every column: quantity, number sent,
  open / fulfilled / cancelled, and a sister guild's name
- When nothing can be sent, the mailbox names the order holding the queue

BUG FIXES:
- An order over twelve stacks is mailed in parts and credited only for what
  each mail carried
- A mail sent to someone else no longer fills the first person's order
- Collecting from the mailbox for an order no longer takes an extra stack
- One person's newer order no longer takes stock their own older order needs
- In a guild with players on different game languages, mailed orders are
  credited correctly
- A refused mail send frees Fulfill straight away, in any language

COMPATIBILITY: no change to how anything travels between players; v1.9.0
works with v1.8.x.

Version 1.8.0:
--------------
NEW FEATURES:
- "Show bank stock in item tooltips" (General settings, on by default):
  untick it to stop item tooltips listing which bank characters hold the item.

CHANGES:
- The "Enable donations" setting is back in the Bank settings, off by
  default. Tick it to have the Donation window pop up at the mailbox for each
  gift.

BUG FIXES:
- On bank characters, the Donation window popped up at every mailbox when
  "Open the Mailbox window at a mailbox" was unticked, with no way to stop it
- On Classic Era, TBC and MoP the CurseForge app did not install LibDBIcon
  (the minimap button library); it is listed as a required download again

COMPATIBILITY: no change to how anything travels between players; v1.8.0
works with v1.7.0 and v1.7.1.

Version 1.7.1:
--------------
NEW FEATURES:
- WoW Forever build (checked on one bank character; multi-player sync there
  not yet tried)
- On WoW Forever, "Highlight needed items" covers the Combined Backpack and
  the bank tabs

BUG FIXES:
- A bank character's own bank read "Old format" between being read and being
  sent to the guild; it now says "Not published yet" in yellow

COMPATIBILITY: no change to how bank contents travel; v1.7.0 and v1.7.1
exchange everything normally.

Version 1.7.0:
--------------
NEW FEATURES:
- GuildShoppingList is built in: a Shopping List tab (what the guild wants,
  what the bank holds, and every reagent the list takes with Needed, Bank,
  GSL, You and Missing) and, for the guild master, officers and the [GSL]
  member, a List Setup tab to search any recipe or item and set counts and
  gather dates
- The [GSL] character's bags, bank and mail are shared like a view-only bank
  character's; Missing is what that character still needs; the tab names who
  to send items to
- Click a row on the Shopping List tab to order that item from the bank
- A + on a crafted item shows the reagents it takes
- The Reagent Tracker window and /togbank tracker
- GuildShoppingList's list and gather dates are copied across once, the
  first time a list editor logs in with both addons enabled

CHANGED:
- ProfessionDB is a new required addon

BUG FIXES:
- A closed TOG Bank window's help, gear, share button and status text could
  turn up on the next addon window that opened
- Two officers changing one setting at the same moment could leave members
  switching between the two values

COMPATIBILITY: no change to how bank contents travel; v1.6.x and v1.7.0
exchange them normally. v1.6.x players do not see the Shopping List or the
[GSL] character's stock until they update.

Version 1.6.1:
--------------
NEW FEATURES:
- Mists of Pandaria Classic build (loads; guild features not yet tested)
- Escape closes the Guild Bank window and every other TOG Bank window;
  "Close windows with Escape" under Appearance turns it off
- /togbank ssync [<name>] asks the sister guilds for their bank now
- The Bankers search matches a guild's name
- With GreenWall, opening the Guild Bank window speeds up sister guilds'
  updates

CHANGED:
- LibDBIcon-1.0 (the minimap button) is a separate required addon now

BUG FIXES:
- A sister guild could overwrite your officer settings; who runs each bank
  character rarely reached the sister guild
- A logged-off sister-guild bank character stayed "online" and was asked for
  the bank for a whole sync cycle before anyone else was tried
- An officer changing one setting could reset another guild-wide (how the
  Sister-guild bank switch got turned off)
- Players outside the guild could ask for the guild's order history
- Shift/Ctrl-click on items did not follow the game's own behaviour
- Below 100% size a window at its minimum overflowed; a size change pulled
  docked windows away, or resized another addon's window
- Escape did not close the Guild Bank window opened on its own
- The Requests window's broom and envelope could be left on another window

Version 1.6.0:
--------------
NEW FEATURES:
- A Shop tab for guild banks that sell: estimates from your price sources,
  shop orders that remember the estimate shown, an officer's open/closed
  sign, a percentage discount, single items taken off sale (Ctrl+right-click)
- Donation points: what you mail to a bank character earns points, valued
  once when it arrives; /togbank donations and a Donations window show the
  board; officers correct a balance with a kept reason
- One guild price list from an officer-named price authority
- One bank across sister guilds listed in Guild Roster: their bank
  characters, orders, fills and bank contents cross between the guilds
- Officers say who runs each bank character (right-click on the Bankers tab)
- "Window and Text Size" slider, 80% to 200%, per character
- A share button on the Guild Bank window for bank characters
- Shop tab carries the Browse tab's full filter set

IMPROVEMENTS:
- Request limits are enforced however an order is placed, count your open
  orders, and reach a member the moment they log in
- Officer settings are in sections (requests, shop, donations and pricing,
  sister guilds) and each setting knows which change is newest
- Browse and Shop read as a waterfall: Type, Qty, Lvl, item, status dot,
  banker; Type and Qty columns only as wide as the longest entry
- A split lands on the order's own partial stack, so an order goes as one
  attachment with one postage
- Every ? help is current; the Donations window shows points and gold value
- Items with a random suffix are one item everywhere: in the mail, the log,
  the search, the bag highlight and the Requests hover; 3.7 MB of unused
  item data no longer loads at login; the Inventory window draws at once

BUG FIXES:
- Sister guilds' bank contents never arrived, and who-runs entries were
  overwritten across guilds
- Members could exceed the request limit from another addon's button
- A version reply about one bank settled a query about another
- Donations through the Mailbox window earned no points; a stack could be
  credited twice on a slow server; transfers between bank characters counted
- Officer settings reached only higher ranks, could be reverted by a stale
  bank character, or reopened ordering with a discount change
- A shared account's donation records wiped each other's; points split
  across spellings of one name; Unique-Equipped items treated as Unique
- The Shop tab did not repaint on a new scan; bank characters took minutes to
  fill in on a busy login; a suffixed item in the mail became a second row

COMPATIBILITY: the way clients pass bank contents around moved onto the shared
sync library the addon ships with. A client on v1.5.1 or earlier and one on
this version no longer exchange bank contents in either direction (requests,
orders, settings, donation points and the price list still cross). Update the
whole guild together, and update DeltaSync with it. A bank character with a
suffixed or enchanted item in its mail is fetched once more by everyone after
the update, then settles.

Version 1.5.0:
--------------
NEW FEATURES:
- The addon is "TOG Bank" on screen; every window is titled that way
- One Guild Bank window (minimap button): every bank's items as one sortable
  list with filters across the top, plus Bankers, Requests and Log tabs; it
  remembers its position, size and tab. The old window is /togbank legacy
- A Mailbox window: the inbox as rows, the game's own click-to-take, Take
  Needed for what open orders are short of, an envelope to return a mail
- Bank characters can hide items from the guild (right-click), or every
  soulbound item at once (Bank settings)
- A bank log: deposits, withdrawals, money and every request event, with who
  was on each side; handed to TOGTools for the long history
- A bank character is told when their update has reached the guild (red /
  amber / green line in every window's bottom bar), and warned on logout
- One search box on the Requests tab; cancelled requests glow so the reason
  is found; a request from an out-of-date guildmate shows their version
- "Keep syncing in a raid group" setting; "Recenter All Windows" button

IMPROVEMENTS:
- Several orders for one person go in one mail, splits included; Fulfill
  Oldest works the whole queue; collecting at the bank swaps unneeded stacks
  in when the bags are full
- Catching up on a bank sends only what changed, fingerprint-checked
- Saved data roughly halved: the old copy of every bank is gone
- Completed and cancelled requests kept 14 days instead of 30
- Every window shares the same title, status bar, help ? and scrollbar

BUG FIXES:
- A bank character's own counts could show doubled
- Banks read as out of date when nothing newer existed; guildmates on the
  old version blocked transfer slots; a bank could stay out of date for days
- Items with a random suffix showed only the base name; requests could show
  "Item 7969"; "[WHISPER-SPAM-FIX]" chat lines; a Lua error in mixed guilds
- Shared accounts: a bank played from two computers no longer publishes a
  stale vault over the newer copy

COMPATIBILITY: bank contents no longer travel between v1.5.0 and older
clients in either direction. Everyone should update; bank characters open and
close their bank once afterwards.

Version 1.4.1:
--------------
NEW FEATURES:
- The Fulfill button collects from the bank as well as attaching to mail
- Every bank character has a permanent four-digit number, assigned by the
  addon and identical on every client (/togbank roster)
- A bank character's fresh scan reaches everyone online within seconds
- Bank tabs coloured by whether your copy is current; hover a red tab for why

IMPROVEMENTS:
- Guild check-ins about a fifth of their former size; offers a single message
- The handshake between two players rides a fast lane separate from bulk data
- Downloads from different guildmates run at the same time
- Nobody is refused at capacity: you are told your place in the queue

BUG FIXES:
- Banks stayed red after their data had arrived, or could never be brought up
  to date because their contents happened to match an older copy
- Late offers were thrown away; requests went guild-wide for banks nobody had
  newer copies of; a leaked send slot made bank characters "busy" to everyone
- The item tooltip listed characters who are no longer bank characters
- Another addon could overwrite this addon's debug category list
- Help text said sharing ran every 3 minutes; it is 10, and after every scan

COMPATIBILITY: v1.4.0 clients cannot read the new check-in or offer messages
and stop hearing offers until they update. Open and close each bank once.

Version 1.4.0:
--------------
NEW FEATURES:
- Bank contents travel as compact numbers rather than item links (85% less)
- A bank's version stamp is written once by the bank character and carried
  unchanged by everyone else
- Guild roster and online tracking moved to LibGuildRoster

COMPATIBILITY: not backwards compatible with earlier versions - see HOW
SYNCING WORKS above.

Version 1.3.0:
--------------
NEW FEATURES:
- Burning Crusade support: a separate TBC build is now published alongside
  Classic Era, with identical features and commands
- Classic Era build updated to the current game patch, so it is no longer
  flagged "out of date" in the AddOns list

Version 0.8.0:
--------------
NEW FEATURES:
- Link-less delta optimization for additional bandwidth savings
- Persistent debug logging system with export capability
- Dedicated debug chat tab support
- Enhanced delta error tracking and reporting

NEW COMMANDS:
- /togbank clearhistory - Clear delta chain history
- /togbank debuglog [N] [filter] - Export debug logs
- /togbank debuglogclear - Clear persistent logs
- /togbank debuglogsave - Save logs to disk
- /togbank debuglogstats - View log statistics
- /togbank debugtabremove - Remove debug chat tab
- /togbank clear-delta-errors - Clear all recorded delta errors
- /togbank deltaerrors - View recent delta failures
- /togbank deltahistory - View delta chain history
- /togbank forcedelta [on|off] - Force delta mode
- /togbank perfstats - Performance metrics
- /togbank persistcheck - Check persistence state
- /togbank test - Run automated tests

IMPROVEMENTS:
- Delta packets no longer include item links (rebuilt on receive)
- Better validation for link-less delta items
- Fixed mail items array format handling
- Converted debug print statements to proper logging system
- Reorganized command help alphabetically
- Enhanced debug output with category filtering

BUG FIXES:
- Fixed delta validation rejecting valid link-less items
- Fixed mail item multiplication in UI
- Fixed 6 locations treating mail.items as hash instead of array
- Fixed command help missing several commands
- Removed duplicate forcefull command
- Cleaned up trailing whitespace in all code files

Version 0.7.0:
--------------
NEW FEATURES:
- Delta sync protocol for 90-99% bandwidth reduction
- Intelligent protocol version negotiation
- Automatic snapshot management and error recovery
- Comprehensive bandwidth and performance metrics
- 5 new commands for monitoring and management

NEW COMMANDS:
NOTE: these five moved under the "dev" prefix in a later release, because they are
diagnostic tools rather than everyday commands. They are listed here in their
current form; "/togbank dev help" lists everything available.
- /togbank dev deltastats - View sync statistics
- /togbank dev protocol - Check protocol adoption
- /togbank dev clearsnapshots - Clear delta cache (removed in v1.5.0; it had nothing left to clear)
- /togbank dev forcefull - Toggle full sync mode
- /togbank dev resetmetrics - Reset statistics

IMPROVEMENTS:
- Dramatically reduced network traffic for inventory updates
- Better error handling with automatic fallback
- Enhanced debug output with performance metrics
- Backwards compatible with v0.6.8 clients

For complete changelog, see CHANGELOG.md

================================================================================
CREDITS
================================================================================

Original Authors:
- Dominion-Myzrael
- GrumpyPlayers (also known as <SG>Soul)
- Lothsahn
- Huntmehuntme-Myzrael

Maintained by:
- Pimptasty

Special thanks to:
- All contributors and testers
- The WoW Classic community
- Users who provided feedback and suggestions

Libraries Used:

Installed automatically alongside Ultimate Bank (required):
- Ace3 framework (AceAddon, AceComm, AceConfig, AceDB, AceEvent, AceGUI)
- VersionCheck-1.0 - tells you when a newer version is available
- LibGuildRoster - guild roster and online/offline tracking (v1.4.0+)
- AceCommQueue-1.0 - orders outgoing addon traffic so messages arrive intact
    (bundled inside the addon before v1.4.0; now a separate addon so it stays
     current instead of quietly falling behind its own releases)
- ItemDB - the offline item database bank contents are named from (v1.4.0+)
- DeltaSync - shared sync library (v1.4.0+)
- LibAceGUIWidgets - the shared search box and window widgets (v1.5.0+)
- ProfessionDB - the recipe database behind the Shopping List (v1.7.0+)
- LibDBIcon-1.0 - the minimap button (v1.6.1+; bundled inside the addon
    before that, so it only updated when TOGBank did). On WoW Forever it is
    not published, so the Forever build carries its own copy (v1.7.1+)

Optional, used when installed:
- GreenWall - when your guilds share chat through it, sister guilds hear
    that you opened the Guild Bank window and update sooner (v1.6.1+)

Bundled with the addon:
- LibDataBroker-1.1

Also used: ChatThrottleLib, which comes with Ace3's AceComm.

================================================================================
LICENSE
================================================================================

Ultimate Bank is released under the MIT License.
See the LICENSE file for the full license text.

================================================================================

Thank you for using Ultimate Bank!

For the latest updates and information, visit:
https://www.curseforge.com/wow/addons/togbankclassic

================================================================================

