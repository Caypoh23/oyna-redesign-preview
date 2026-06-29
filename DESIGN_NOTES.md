# OYNA — 2026 Redesign Design Notes

Synthesis of 8 competitor/market dossiers, grounded in the locked tokens
(`_ref/tokens.css`) and the 5 built screens (`_ref/child.html`, `_ref/parent.html`).
This is the brief the screen builders build to.

---

## 1. POSITIONING

**OYNA is the first *real-money* allowance bank for families that feels like a premium fintech, not a toy — where a kid earns actual money by doing tasks, and a game layer rides on top without ever pretending to be the money.**

**The core UX bet:** treat the 9-year-old and the low-tech grandparent as the *same user* — both need one obvious action per screen, plain words, and the real balance as the anchor. We win by being radically simple and *serious* (Cleo / Cash App / Revolut coded), and we keep coins/XP as a quiet game strip that never competes with cash. Money is the truth; the game is the wrapper.

---

## 2. DUAL-AUDIENCE PRINCIPLES

1. **One primary action per screen.** Exactly one large teal button (`.btn-primary`, 56px); everything else is a text link or ghost button. *Why:* two equal CTAs force a decision neither a kid nor a grandparent wants to make.
2. **Real money is the hero, always.** The spendable balance is the single biggest element (`.balance-block .amount`, 58px Space Grotesk, tabular). Coins live in a smaller gold pill labelled "игровые баллы." *Why:* if points look like cash, both audiences confuse spendable money with score.
3. **Two lanes, never blended.** Real money (teal/neutral, local currency) and game points (gold, "коины") are visually and verbally separate on every surface. *Why:* it's the entire trust premise — Greenlight's credibility comes from sandboxing Level Up from the debit balance.
4. **Icon + label, never icon alone.** Every tab, action, and status chip carries a word. *Why:* NN/g — icon-only fails seniors *and* pre-readers; the picture helps the kid, the word helps the grandparent.
5. **Recognition over recall.** Name, avatar, balance, current task, and goal progress are always on-screen, never one tap away. *Why:* neither user should hold a number, code, or prior choice in their head.
6. **Big tabular numbers.** All money uses `.num` (Space Grotesk, `tabular-nums`) so digits never shift width as they count up. *Why:* proportional figures shimmy during animation and read amateur.
7. **Plain language, one term per concept.** Always "задача," "коины," "баланс," "Заблокировано до выплаты" — never jargon ("escrow," "категории," "KYC"). Buttons are verb-first ("Оплатить," "Выплатить," "Спросить маму"). *Why:* a grandparent must understand every word without thinking.
8. **Forgiving by default.** Every real-money action gets a confirm step that echoes the amount in words ("Добавить 5 000 Алишеру?") plus undo, and a prominent back on every screen. *Why:* kids tap fast, seniors tap by accident — a misfire must never move money.
9. **Big targets, taps not gestures.** Primary controls ≥56px, ≥48px floor, ≥8px spacing; core flows are taps and full-width swipes only — no drag, long-press, or pinch. *Why:* fine gestures silently exclude both under-9 motor skills and senior dexterity.
10. **Status is explicit — word + icon + color, never color alone.** "На проверке у мамы" with the gold `.check.pending` ring; "Выплачено" with a teal check. *Why:* color-blind/low-vision users miss color-only state, and ambiguous state erodes trust in a money app.

---

## 3. INFORMATION ARCHITECTURE

Flat 4-tab bottom bar both sides (matches `.tabbar`), text label under every icon, ≤2 levels deep to any core task. No hamburgers, no nested drawers.

### CHILD (dark) — `Главная · Задачи · Кошелёк · Jarvis`
- **Главная** — balance hero → `Оплатить / Перевести` → one Jarvis nudge → today's tasks (max 3) → nearest goal card. Answers "how much do I have / what do I do next."
- **Задачи** — full task list grouped (Сегодня / На проверке / Готово), ordered by due time (never random — Greenlight's worst complaint). Tap to complete; can *propose* a task to the parent (Revolut two-way loop).
- **Кошелёк** — card hero, QR pay / transfer / save row, the coins lane (subordinate gold pill), then a single chronological activity feed (cash + coins + allowance in one ledger, date-grouped).
- **Jarvis** — chat-as-OS (Cleo). Answers render as cards in the thread, suggestion chips under the composer, "can I afford it?" verdict, weekly recap ritual.

*Why 4:* one job per tab, money home first, the game assistant as its own destination — not crammed into a toggle.

### PARENT (light) — `Дети · Кошелёк · Задания · Ещё`
- **Дети** — parent wallet float + top-up → stacked kid cards (balance, coins, "N на проверке" badge). Whole family readable in 3 seconds; tap a kid to drill in. Multi-child in ONE session (Revolut's #1 complaint is one-phone-per-kid).
- **Кошелёк** — parent balance, top-up, **auto-allowance** ("автопополнение"/payday) schedule, transaction history across all kids.
- **Задания** — create/assign tasks (per-kid, one-time vs recurring), the **Payday bulk-approve** queue, photo proof review, all-or-nothing vs partial payout setting.
- **Ещё** — per-kid spending controls (card on/off, limits, blocked categories), savings goals, co-parent, settings. Progressive disclosure: safe defaults pre-filled, power users dig in.

*Why 4 (down from 8):* collapse the controls maze; surface only what the parent does daily. Freeze/limits stay reachable but out of the primary path.

---

## 4. THE MONEY MODEL, MADE VISIBLE

**Two lanes that touch only at defined moments:**
- **REAL money (the truth):** parent tops up parent wallet → tasks have a real payout → child marks done → parent approves → cash lands on the child's spendable balance/card. Spent via card + QR; saved into goals.
- **GAME points (the wrapper):** coins/XP/levels reward consistency, earned only by real actions, spent only on status (level titles, cosmetics) — **never convertible to cash, never earned by spending.** Rendered gold, always smaller/lighter than the cash balance, always labelled "игровые баллы."

**Earn → Save → Spend loop:**
1. *Earn* — task → "На проверке" (held/pending, visible) → parent approves → **balance ticks up with a count-up + light haptic.** The number moving *is* the reward (replaces badge popups).
2. *Save* — named goals with the kid's own title + a fill bar ("Наушники · 60 000 / 90 000 · осталось 30 000 ≈ 12 задач"). Goal money is non-spendable by default (Revolut Pockets); moving it back is an explicit act. Optional round-up / auto-allocate-a-slice default (Monzo) does the saving for them.
3. *Spend* — card as hero object; QR pay is the keypad-first one-tap flow (Cash App). Card + QR are the two spend rails for the local market.

**Payday (the differentiator):** parent's bulk-approve queue. All pending tasks across a kid pre-checked → one tap "Выплатить всё · 180 коинов." Photo proof inline, "Снять все" to deselect. Nobody else has this.

**Auto-allowance ("автопополнение"):** scheduled recurring transfer (Revolut's most-loved feature), fixed payout time + a day-before reminder push so the parent can pause/top-up. Runs itself — zero weekly effort for a low-tech parent.

**Parent spending controls:** card on/off as a single hero toggle, per-method (contactless/online/ATM) toggles, per-kid limits, blocked categories with sensible unsafe-blocked-by-default — all invisible to the child, all out of the daily path. Just-in-time approval inside the flow (Cash App Approved Contacts) over pre-locking. Real-time push on every child spend = the parent's core trust signal.

---

## 5. COMPETITOR TEARDOWN

| Source | What we steal | Why |
|---|---|---|
| Cleo | Chat-as-OS Jarvis: answers render as cards in the thread, suggestion chips, "can I afford it?" verdict, weekly recap ritual | A kid never hunts a menu; the highest-value money-literacy moment is a one-sentence verdict against the real balance |
| Cleo | "Clarity over personality" copy law + user-selectable tone, ceiling gentle | Witty line always rides on top of an unmissable number; never shame a child about money |
| Revolut <18 | Auto-allowance "payday" + non-spendable savings Pockets + daily-ticking interest | Most-loved feature; friction on raiding savings teaches restraint; visible growth proves saved money grows |
| Revolut <18 | Reuse the premium adult design language for the kid surface (big balance, gradient card hero, circular quick-action row) | Reads serious and trustworthy, not toy-like — exactly our bet |
| Greenlight | Real vs game economy strictly sandboxed; all-or-nothing vs partial payout toggle; family-at-a-glance stacked kid cards | Sandboxing is the trust premise; payout mode is a real teaching choice made once; parent reads the family in one screen |
| Greenlight | Save→Spend as a request-and-approve loop, surfaced as a one-tap parent approval card | Autonomy without removing the guardrail; teaches "ask before you raid savings" |
| GoHenry/Acorns | Chore-approval loop as the app spine + virtual-card-now / physical-later | Work→money link is the product; don't gate first "aha" behind 7-9 day card mail |
| GoHenry/Acorns | Named savings goals with kid's own photo + parent-funded interest; real "Give" option | Photo makes the future purchase feel owned (drives ~3x more saving); giving is a real action |
| Cash App / Step / teen banks | Keypad-first QR pay, card as customizable hero, "Спросить родителя" request flow, single chronological activity feed | Pay feels as fast as a text; card art is the one safe place to be "fun"; Ask replaces begging texts |
| Cash App / teen banks | Real-time parent push on every spend/earn; private-by-default identity | Live oversight is the parent's primary trust signal; strangers must never initiate payments to a minor |
| Monzo/Mercury/Wise | One-accent discipline, oversized tabular hero balance, skeleton loaders + optimistic UI, Wise-style vertical-timeline for multi-step money events | Restraint reads as competence; spinners on money screens kill trust; "where's my money" becomes a calm status story |
| Tasteful-gamification synthesis | Milestone-only celebration (first card spend, goal reached) + streak with a safety valve + shame-free goal-oriented copy | Over-confetti reads cheap in finance; streaks must feel recoverable not punishing; "ты в 4 000 от наушников," never "ты отстаёшь" |

---

## 6. WHAT WE DELIBERATELY AVOID

- **Childish chrome** — no mascots, no emoji-as-icons, no bubbly/rounded display fonts (Fredoka), no rainbow gradients, no cartoon confetti. The exact "kids app, not premium" tells the founder rejected.
- **Virtual-only / pretend coins as the point** — the money is real; coins never convert to cash, never get earned by spending (Fortune City's trap).
- **8 tabs / hamburgers / deep nesting / swipe-to-reveal** — both audiences fail at discovery; everything reachable in 1-2 obvious taps.
- **Two competing CTAs, color-only state, placeholder-only labels, auto-advancing carousels, disappearing-only toasts** — they break recognition and force recall.
- **Jargon** — no "escrow," "категории ограничений," "KYC." Plain words only.
- **Roast/shaming tone, coercive streak nags, time pressure on money actions** — Cleo's reputational liability; never near a child's money confidence.
- **Predatory monetization** (cash-advance/express fees), dark-pattern cancellation, hidden card fees, paywalled basic education — Cleo's $17M FTC lesson; balances/top-ups/cancellation stay honest and trivially reversible.
- **Minimalism-gone-too-far** — N26's failure: icon-only, ultra-low-contrast gray-on-black. Keep just-enough signal (category icons, credit/debit color, date headers) and push contrast/size *past* WCAG minimums for vision-stressed users.
- **Accent leak** — teal is a scarce CTA/state signal only; never as text, background, or decoration. Gold is for coins/money only.

---

## 7. PALETTE

### KEEP (primary, locked): "Cleo-minimal" — near-black + refined teal + gold
The locked tokens stay primary. Palette is just CSS tokens, so the founder can swap later, but this is the recommended ship direction.

- **CHILD (dark):** bg `#08090C` · surface `#101218` · accent teal `#1FE3C2` · secondary gold `#FFCB5C` (coins only) · text `#FAFBFC`. (Jarvis violet `#B49BFF` reserved for the assistant only.)
- **PARENT (light):** bg `#FAFBFC` · surface `#FFFFFF` · accent teal `#07A88E` · secondary gold `#D98C12` · text `#0B0E14`.

*Why keep:* it already nails Cleo/Cash-App premium, the 5 built screens prove it, and the teal/gold lane split is load-bearing for the two-currency model.

### ALTERNATE A — "Indigo Step" (Cash/Step-coded, electric & confident)
*Mood: nightclub-fintech — deep indigo canvas, one electric lime that pops like cash.*
Child-dark · bg `#0B0B12` · surface `#16161F` · accent (lime) `#C8FF4D` · secondary (coins, amber) `#FFB638` · text `#F4F4F8`.

### ALTERNATE B — "Monzo Cream" (warm, human, premium-light)
*Mood: warm cream paper + ink + a single coral — calm, friendly, grown-up; flips parent-side to a light-first identity.*
Child-dark · bg `#15110F` (warm near-black) · surface `#221C18` · accent (coral) `#FF6A4D` · secondary (coins, brass) `#E0A33C` · text `#FBF6EF`.

Both keep the rules intact: one saturated accent for CTAs/state, a distinct warm-metal secondary reserved strictly for coins, near-monochrome everywhere else.

---

## 8. TYPE & COMPONENT NOTES

**Type (confirmed):** **Manrope** for all UI/labels (400–800). **Space Grotesk** for display + every number (`.num`, `.display`), `tabular-nums` on globally for money so balances don't shimmy. Balance hero ~58px / weight 600; section headers 15px / weight 800; body 15–16px floor; survive 200% text scale (guard with `screen_render_stress_test`).

**Existing components in `tokens.css` (reuse, don't reinvent):** `.btn` family (primary/ghost/soft/white/danger, sm/lg), `.card`/`.card-2`/`.tile`, `.li` hairline list rows + `.mono-circle`, `.task` rows + `.check`/`.check.done`/`.check.pending`, `.pill` set (teal/gold/success/danger/ai) + `.coin`, `.chip` + `.segmented`, `.tabbar`/`.tab`, `.bar`/`.bar.gold` progress, `.avatar` set, `.balance-block`, `.bankcard` (teal/ink), `.keypad`, `.qr`, `.goalcard`, `.nudge` (Jarvis one-liner), `.toast`, `.sheet`/`.scrim`, `.empty`, chat primitives (`.msg.bot`/`.msg.me`/`.mini-stat`/`.quick`/`.composer`).

**NEW components the new screens need:**
1. **Amount keypad result** — the keypad-first pay/transfer/top-up screen: tappable-amount-as-input (the big `.num` *is* the field, keypad slides up), currency unit small beside it, single confirm with echoed amount. (Cash App keypad-as-home.)
2. **Savings-goal hero** — full-bleed goal card with the kid's own photo, title, fill ring, and "осталось X ≈ N задач" remainder; the emotional centerpiece of Save.
3. **Success / milestone screen** — restrained celebration: count-up of the new balance + gold shimmer + light haptic + teal checkmark, one "Готово" button. Fires on real milestones only (first card spend, goal reached, payout) — never on signup or per-point.
4. **Role-select card** — onboarding's first decision: two big icon+label cards "Я родитель" / "Я ребёнок," nothing else on screen.
5. **Stepper / single-decision wizard step** — one question per screen with a progress indicator and a "сделать позже" escape, for parent setup (create family → add child → first allowance/task) and confirm-with-echoed-amount dialogs.
6. **Vertical money-timeline** *(stretch)* — Wise-style left-rail with green checkmarks for multi-step events (задача одобрена → коины начислены → деньги добавлены → можно тратить), so kid and parent always see where the money is.
