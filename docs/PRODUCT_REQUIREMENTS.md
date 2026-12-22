# Product requirements — gxyz6130 · Between Us

This document records confirmed product requirements gathered from the user's previous website-design conversations. It is a living specification. Items marked **verify** require inspection of the user's actual legacy data/configuration or a focused design decision before implementation.

## 1. Product identity and boundaries

- Product name: **gxyz6130 · Between Us**.
- Brand identifier: `gxyz6130`.
- Brand tagline: **Every word has a place between us.**
- Build a genuinely new implementation. Do not fork, copy, or transplant the old site's code.
- The old site is a reference for behavior and data compatibility, not a codebase.
- Redesign page structure, settings, dialogs, and visual treatment as needed.
- A refined, warm, high-quality visual style; the selected orange/blue palette is confined to visual styling. Do not use those color names in product names, feature labels, explanations, or interface copy.
- Mobile-first; settings and dialogs should follow the active theme.
- Keep cards, gifts, and red-envelope UI compact.
- Do not use emoji combinations as substitutes for designed illustrations or animations.
- The user explicitly excluded the drawing feature from migration to the old original website; do not introduce a drawing feature into this rebuild unless the user asks for it.

## 2. Conversation and messages

### Core chat
- Two-sided conversation with message bubbles, avatars, nicknames, timestamps, and persistent history.
- Preserve message order and original send timestamps when editing.
- Historical messages should retain the nickname that was in effect when each message was created; changing a nickname must not rewrite old messages.
- Long-history scrolling previously felt laggy. The new implementation must investigate and optimize history loading and scroll performance.
- Message action controls must not reserve large invisible vertical areas or create unnatural gaps between messages. Hidden controls must not intercept taps.
- A message action surface may appear on interaction, but it must float/overlay rather than inflate normal message layout.

### Message actions
Confirmed previously existing actions include quote/reply and favorite; deletion was also present in the old site's action area. The new site should support the following product decisions:

- Copy: available for either side's ordinary messages. Copy text to the system clipboard only; do not create a message, alter the original, change its timestamp, or notify the other side. Copy only readable text, not bubble/avatar/time/UI.
- Copy behavior by content:
  - ordinary text: full message text;
  - assembled word-card message: complete assembled text;
  - choice result: question and selected result;
  - red envelope: readable blessing and related text;
  - gift: gift name and blessing;
  - image-only/no-readable-text: explain that there is no text to copy;
  - quoted message: current message text (whether quoted source text is included: **verify**).
- Recall/withdraw: only the current user's own messages; no time limit; always ask for confirmation. After confirmation, replace content in place with a system-style notice such as “You recalled a message”. Preserve the position as a placeholder. Do not reveal recalled content. Do not restore it. It must no longer trigger later random replies or card assembly. Do not change other messages' order or timestamps and do not trigger a new character reply. Recalled content cannot be edited, copied, or favorited.
- Edit: only the current user's ordinary text messages. Edit inline in the original bubble, with original text prefilled; do not move editing into the composer. Provide cancel and save. Do not create a new message or change position, avatar, alignment, or original send time. Show only the latest version and mark it “Edited”; no edit-history UI. Show the marker only after actual content changes. Reject blank content. Bubble height adapts to text. Editing must not retrigger replies, red envelopes, gifts, assembled cards, or other random events.
- Special messages: copy readable text only; no edit or recall.
- Earlier action-area design direction: compact quick actions (quote, copy, favorite, more); edit and recall can live in a secondary “more” menu and only appear for the user's own ordinary text messages. Preserve existing delete behavior only after its exact semantics are verified.
- The user has not yet separately confirmed the final placement/order of all action controls; treat that detail as an interaction-design item to validate.

### Typing indicator
- The old typing indicator's presentation did not meet the user's expectations; redesign it rather than copying its previous appearance.
- The user previously considered a range of alternatives. Exact final selected animation/appearance: **verify from prior design artifacts before implementation**.

### “Apples together” illustration
- The user requested a custom-drawn illustration, not emoji.
- Two apples: red apple slightly larger/taller, embracing the green apple; green apple should remain visible and red apple should not be heavily obscured.
- The red apple's arm/hand was explicitly removed; keep it removed.
- Preserve the previously approved overall composition and subtle decorative motion if this feature is included in the new site. Reconfirm the final illustration asset/reference before recreating it.

## 3. Nicknames

- Nickname changes affect new content only; historical messages keep the nickname recorded at creation time.
- New messages, red envelopes, and gifts use the nickname in effect when generated.
- The display name “You” follows the nickname the character gives the user (`nicknameForMeCurrent`), not the user's own note for the character.
- User-originated red envelopes and gifts display the user's own note for the character (`partnerName`).
- The character's self-nickname (`nicknameSelfCurrent`) must not replace the mutual nickname/note.
- Nickname-change reminders are persistent conversation timeline events, not chat bubbles; similar to a “nudge/pat” event. They do not disappear automatically and use system typography.
- Integrate nickname-related behavior into Chat Settings → Nickname.
- Remove preset/example nicknames.

## 4. Red envelopes

- Both participants can send red envelopes.
- The sender can customize amount and blessing text.
- Character-initiated red envelopes use configurable probability, randomized amount within a configurable range, and a user-maintained blessing pool.
- Evaluate the character's red-envelope chance once after each user-sent message.
- The character's handling time for a received red envelope is randomized between **5 seconds and 43,200 seconds (12 hours)**; this range should be configurable.
- Clicking an incoming envelope must not automatically accept it. Open a simple detail view where the user chooses **Accept** or **Return**.
- The character's return/accept behavior is randomized according to configurable probability.
- Both accepting and returning should be represented clearly in the recipient's own conversation view.
- Show an avatar indicator for the sender.
- Red-envelope presentation is compact and simple, distinct from ordinary chat bubbles.
- Remove redundant “sent a red envelope” prompt text/bubble if the envelope card itself already communicates the event.
- Preserve the established red-envelope visual treatment independently from ordinary message bubble/theme styling; do not recolor its iconography/text merely because the chat theme changes.

## 5. Gifts

- Two-way gift sending and receiving.
- Gift library, favorites, received/sent records, and configurable character-initiated gift probability.
- Gift blessing cards use a separate, independently managed library.
- Blessing cards support batch entry: one line equals one card.
- Users can accept or return incoming gifts.
- When either side accepts a gift, show an acceptance event in that side's own conversation, analogous to a message event.
- Gift cards are compact, simple, and separate from ordinary chat bubbles.
- Show an avatar indicator for the sender.
- Gift behavior and probability must be configurable.

## 6. Word cards, letters, and assembled cards

- Support a user-managed word-card/card pool.
- Support importing existing card files; preserve content and provide validation, import preview, and actionable error messages. Do not assume an undocumented legacy file format.
- Support spontaneous letters/cards with configurable probability and interval. Local scheduled timers pause when the page is closed.
- Assembled word-card output is one ordinary chat message inside a normal message bubble.
- Do not draw a separate frame around every individual card fragment.
- Separate fragments on the same line with one space; preserve line breaks/multiple lines.
- Both free assembly and random assembly modes were selected.
- Repeated use of the same card is allowed.
- Assembly can be triggered by ordinary replies, spontaneous letters, or autonomous initiation (“free” trigger mode).
- If random assembly fails, send the original assembled combination rather than dropping the message.
- Previously discussed test settings: 2–6 fragments per assembly; ordinary-reply trigger chance 20%; autonomous initiation checks every 6–18 hours with 35% trigger chance. Treat these as legacy known defaults and verify before making them new-site defaults.
- The user wants equal-probability random selection with no hidden bias. When sampling from a pool, every eligible item should have equal probability; avoid first choosing a category and then sampling within it unless the user explicitly configures category weights.

## 7. “Choices” feature

- Include choice questions/options and allow the character to make a randomized selection.
- The user does not need to configure how many options the character may select.
- When multi-select is enabled, the character chooses a randomized number of options.
- The user previously considered whether the character should decide single vs multiple selection; final selection policy should be verified.
- Coin flip and random draw/lottery were selected as choice modes.
- Present results as a chat card/message.
- Place “Choices” in the composer’s right-side three-dot menu, alongside Red Envelope and Send Gift.
- The menu must not cover or obstruct the three-dot trigger.

## 8. Character status and randomness

- Status changes are governed by two independent random gates:
  1. First independent test: `Math.random() < 0.5` to determine whether the character is “present”.
  2. Second independent test: `Math.random() < 0.5` to determine whether the character “wants to change”.
  3. Only if both gates pass, select uniformly from all valid statuses.
- Do not sample by status category/group; each valid status must have equal probability.
- The current status is not excluded; selecting the same status is allowed and counts as a completed change.
- If the same status is selected, update the timestamp and schedule the next interval normally.
- If either gate fails, retain current status and its existing timer; do not reset the interval.
- Only a successful selection resets the next interval.
- No forced status change based on how long the current status has lasted.
- Settings explanation must describe this behavior accurately.

## 9. Notification sounds

- Two distinct sound categories: ordinary notifications and call/video invitation notifications.
- Ordinary sound is shared by all non-call events (ordinary messages, red envelopes, gifts, “pat/nudge” events, etc.); do not split each event into a separate sound category.
- Call/video invitation uses its own distinct sound.
- Sounds should be short, single-play, non-looping; do not use conventional telephone ringtones.
- Each category supports enable/disable (including none), sound selection, preview, custom audio URL, and local audio upload. Keep category configurations independent.
- A volume setting may be provided; verify whether the latest preference is separate volume per category or a shared volume.
- Selected candidate sounds from prior review (latest expanded selection): #3 Minimal Pop Click UI 1; #5 Minimal Pop Click UI 3; #17 Pop Click; #21 Short Digital Notification Alert; #24 Notification Alert I; #28 Notification Chime; #31 UI Pop Up 1; #34 UI Pop Up 6; #37 UI Pop Up 11; #38 UI Pop Up 5.
- Actual audio files and licensing must be checked before bundling. Do not fabricate direct MP3 URLs or claim these assets are bundled before files are acquired and verified.
- Browser/Android background suspension may prevent playback when the page is fully suspended; do not promise guaranteed background playback. Audio playback may require an initial user gesture.

## 10. Settings and interface quality

- Settings should be organized and mobile-friendly; avoid layouts where lower controls become unreachable behind a fixed/oversized panel.
- Follow the active appearance theme for settings and dialogs except for explicitly fixed special-card designs such as red envelopes.
- Compact controls and cards; avoid oversized modal/card layouts.
- The composer three-dot menu must not obscure its own trigger.
- Maintain natural message spacing and avoid layout shifts from hidden controls.
- Long conversation history must remain smooth when scrolling upward.

## 11. Data compatibility and migration

- New site must accept the old site's word-card data file(s) and use imported cards normally.
- Before implementing the importer, inspect the actual legacy files. Document supported formats and versions.
- Import flow: select file → parse/validate → preview counts and representative content → confirm import → report successes and invalid rows with clear reasons.
- Do not silently discard unknown fields or rewrite original text.
- Avoid duplicates only under an explicitly documented rule; do not deduplicate by accidental normalization.
- Keep export/backup in mind so user-created data is portable.

## 12. Open questions / verification before implementation

- Exact legacy card file formats and example files.
- Exact old-site settings/defaults for red-envelope amounts, probabilities, gift probabilities, card pool, autonomous message intervals, and user-defined pools.
- Final typing-indicator visual/animation selection.
- Final single-vs-multi choice selection policy.
- Exact semantics of the old delete action and whether it remains separate from recall.
- Whether quoted-message copying includes the quoted source.
- Confirm final selected sound list and per-category volume behavior; do not bundle audio without verified assets and licensing.
- Whether the “apples together” illustration should be included in the new site, and obtain the approved reference/asset.
