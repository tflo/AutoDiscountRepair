To see all commits, including all alpha changes, [*go here*](https://github.com/tflo/AutoDiscountRepair/commits/master/).

---

## Releases


#### 1.1.1 (2026-12-12)

- Forever: Do not round to Silver in chat messages. We aren’t as rich as we are in Retail.
- Forever: Set default Discount threshold to 10%, which seems to be the discount cap in Forever (it remains 20% for Retail). Only affects new installs.
- Forever: Set default Increased Repair Costs message threshold to 5 Silver (it remains 5 Gold for Retail). Only affects new installs.
- If you had already loaded the addon in Forever, and want to use the new defaults, you have to set the values manually: 
    - `/adr 10%` to set the Discount treshold to 10%
    - `/adr 0.05` to set the Increased Repair Costs threshold to 5 Silver (0.05 Gold). This is only relevant if you have the Increased Repair Costs chat messages enabled (toggle with `/adr costs`).
    - Alternatively, to get the new defaults, you can logout --> delete ADR’s saved variables file --> log in again.
- BTW: `/adr help` or `/adr h` shows you all available commands as well as all your current settings (and the defaults in parentheses), also in Forever.

#### 1.1.0 (2026-12-11)

- Don’t punish guild-less players with a nil error when they try to print the Help text. Print “n/a” as settings value for guild repair and guild-only repair instead.
- Increase the discount percentage check tolerance to `0.1` (was: 0.01), to avoid overly pedantic “we have a calculation mismatch” messages.
- Forever: Add the missing ranged weapon slot (18), needed for correct repair cost evaluations.
- Forever: Do not construct a “name-realm” guild name, just use the name. This may need further testing.

#### 1.0.10 (2026-12-02)

- toc: add compatibility flag for 12.1.7.

#### 1.0.9 (2026-10-10)

- toc: Add 12.1.5 compatibility flag; remove old flags.
- toc: Add compatibility flag for Forever beta (16001).
    - This is experimental, as I haven’t purchased beta access.
    - If you notice minor glitches in Forever (for example, the occasional Lua error when doing a specific thing), please report them at the [Issue tracker](https://github.com/tflo/AutoDiscountRepair/issues).
    - If you experience major issues (for example, Lua errors immediately upon login), please disable Auto Discount Repair and report them to the [Issue tracker](https://github.com/tflo/AutoDiscountRepair/issues).

#### 1.0.8 (2026-06-14)

- toc bump, no changes.

#### 1.0.7 (2026-02-17)

- Prevent debug prints from producing errors while not in debug mode. Stupid me.
- Remove a Blizz color constant that seems to be nil in 12.0.1.
- Remove old interface version numbers from toc.

#### 1.0.6 (2026-01-17)

- Bumped compatibility flags to 12000+
- This is unapproved, but the dumb Blizz changes forces us to do this, 
- because otherwise a still working addon would be deactivated flat out.

#### 1.0.5 (2025-12-03)

- Change license, add CONTRIBUTING/CLA.
- Update readme/description.
- toc: compat flag 110207

#### 1.0.4 (2025-10-07)

- toc bumped to 110205.
- Minor cosmetic changes to Help print.
- Added private login debug to observe strange differences between durability at logout and login (not activated for users).

#### 1.0.3 (2025-09-22)

- Print repair costs difference only when there is one (should only affect the login message).
- Reworked random-messages system.
- Increased number of possible no-repairs-needed random message combinations to 650.
- Minor refactoring.

#### 1.0.2 (2025-09-18)

- Minor optimizations, DB versioning. 
- Changed a few messages.

#### 1.0.1 (2025-09-18)

- Sanitize custom discount input to nominal values (cosmetic). 

#### 1.0.0 (2025-09-18)

- This update brings you what you’ve been waiting for: more random messages at the merchant when there’s nothing to repair :-)
- Changed Shift modifier to prevent auto-repair but still printing the discount calculation.
- Added Shift-Ctrl modifier to completely ignore the merchant interaction event.
- Added `repair` as command argument to toggle auto-repair:
    - Allows you to disable auto-repair w/o unloading the addon.
    - If disabled, it gets auto-enabled at next login (not reload).
    - Argument not exposed in normal help or description, since probably no one needs this.
    - You can achieve the same effect by holding down Shift when opening the merchant.
- Added `Help` and `H` arguments. This is the extended version of `help` and `h` and lists also the `dm` (debug mode) and `repair` (see above) arguments.
- Refactored all messages, moved all strings to init, changed some.
- Less complaining and better sanitizing of weird command input.
- Improved the no-guild-info-retrieved warnings.
- Various minor changes, major cleanup.

#### 0.7.2 (2025-09-15)

- More tolerance for discount validation.
- Debug tweaks.

#### 0.7.1 (2025-09-15)

- The message when there is nothing to repair is now random.
- Minor tweaks.
- Readme/description updated.

#### 0.7.0 (2025-09-14)

- The player now gets fat red warnings if the attempts to fetch guild info fail (after login).
    - Important because retrieving the guild name is crucial for applying the correct guild-related settings (paying with guild funds).
- Longer delays after login before fetching guild info.
- Longer delays between the retries to fetch guild info.
- Code optimizations, better comments and debug.

#### 0.6.4 (2025-09-13)

- Fixed bug when toggling the `guild` setting.
- Refactored slash cmd.

#### 0.6.3 (2025-09-12)

- Refactored init and events.
- Reformatting.

#### 0.6.2 (2025-09-12)

- Slight change to the DB structure.

#### 0.6.1 (2025-09-12)

- Updated toc/docs.

#### 0.6.0 (2025-09-12)

- Initial release for CF.

