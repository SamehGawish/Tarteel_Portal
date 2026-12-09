# Tarteel Portal: design notes

Living document. It records decisions already made, decisions still open, and how the big wishlist should be sequenced. Update it when a decision changes.

Last updated: 2026-12-08

---

## 1. How a student's price is built

Every enrollment (one student, one semester) has a **base price** and up to three **deductions**. The database is the single source of truth for all of them. The browser only displays what the database stored.

| Piece | Column | Who sets it | Notes |
|---|---|---|---|
| Base price | `semester_total` | App at enrollment | Juniors: tier-1 price of that semester (`semester_junior_pricing`). Brothers/Sisters: the teacher's fixed price. |
| Admin discount | `manual_discount` | Admin, in the enrollment form | Free-form dollars. Counts as a real discount. |
| Family discount | `family_discount` | Database (`recalc_discounts`) | Juniors only. Base price minus the price for N children (N = active junior enrollments in that family in that semester, capped at 4). |
| Late-registration discount | `late_discount` | Database (`recalc_discounts`) | Optional, see section 3. |
| Total deductions | `discounted_amount` | Database | `manual + family + late`. The existing balance formula keeps working because it only ever reads this column. |
| Balance | `outstanding_balance` | Generated column | `semester_total - discounted_amount - amount_paid`; waived is always 0. |

Order of operations: base price, then family discount, then admin discount, then late discount (a percentage of what is left).

Waived enrollments are untouched by all of this: `discounted_amount = semester_total` and the balance is 0.

### Why this replaced the old behaviour
Before, the Families tab worked out the family price in the browser while the dashboard read the stored `semester_total` (always the 1-child price). Five siblings showed $200 each on one screen and $300 each on the other. Two calculations of the same fact will always drift apart. Now the database stores it and both screens read it.

### Staggered family enrollment (open policy question)
The family price depends on how many children are enrolled, so enrolling a sibling later lowers the price for the children already enrolled. Example: child A enrols alone and pays $300. A fifth sibling enrols later and every child now owes $200. A now has a $100 credit.

Currently: nothing moves the credit automatically. A shows a negative balance (an overpayment, which is acceptable for a non-profit issuing receipts). The admin can record the next payment for the new sibling and treat the credit as already collected.

Decision needed: should a sibling's credit be applied automatically to the family's other balances (family-level netting), or stay as a visible credit until an admin acts? Recommendation: keep it visible and manual until it is clear how often it happens.

### Subsidies reporting
Family discounts must not count toward "Funds Subsidized". Check the `funds_subsidized` definition in `semester_summary_view` and confirm it uses only waived tuition (and/or `manual_discount`), not `discounted_amount`. If it uses `discounted_amount`, change it to `manual_discount` plus waived tuition.

---

## 2. Staggered payments

Payments are recorded per student in the `payments` ledger. A family payment is split alphabetically by child (`apply_payment`). Paying for one child now and enrolling another later is fine: the second child gets their own enrollment, their own balance, and the family discount is recalculated for all children in that family and semester at that moment.

---

## 3. Late-registration discount

### What it does today
- A text field on the enrollment form asks why the student is registering late. Leaving it blank means no late discount.
- Once there is text, a toggle appears: **Apply remaining semester discount**.
- The student pays the share of the final price that matches the share of the semester still remaining, counted in calendar days between the semester's start and end dates. Class days and the schedule are ignored.
- Formula: `remaining days = end date - max(registration date, start date) + 1`, `total days = end - start + 1`. Late discount = `final price x (1 - remaining / total)`, where the final price is the base price after the family discount and the admin discount.
- It applies to all programs. The date it was applied is stored (`late_discount_applied_on`) rather than a percentage, so the number can always be recomputed from the same inputs. The reason is stored in `late_reason`.
- It is not applied to waived enrollments. It cannot be applied once the semester has ended.

### Decisions
- Calendar-day proration is intentionally simple. It needs no class construct and is easy to explain to a parent.
- The calculation is isolated in one place (`recalc_discounts` in the database, `getLateInfo` in the app). If a schedule is ever added, swap "days remaining" for "sessions remaining" there and nothing else changes.

### What not to do (yet)
- **No discount for attendance.** A student who attends two thirds of the classes because of absences should not get a discount automatically: absences are not the school's cost saving, and tracking them into prices creates arguments. Revisit only if there is a written policy.
- **No schedule-based proration until sessions exist** (section 4).

### Open questions for the admin
1. Confirm the interpretation: the student pays only the remaining share (not a discount equal to the remaining share).
2. Is the start date counted as a full day (current behaviour)?
3. Should there be a cutoff, for example no discount below 25% of the semester remaining, or a minimum charge?
4. Who may apply it? Today any logged-in admin; the reason text is the audit trail.

---

## 4. The class construct (not built yet)

Almost every item on the long wishlist needs the same missing building block. Today a student belongs to a teacher, a level and a semester through the enrollment. There is no "class".

Proposed model, in build order:

1. **Halaqa**: one class group in one semester. Fields: semester, program, teacher, level, name, meeting days and time, room. This replaces the implicit (teacher + level + semester) grouping and removes the `teachers.levels` mismatch. An enrollment points to one halaqa.
2. **Session**: one dated class meeting of a halaqa, generated from the schedule across the semester's start and end dates, minus holidays. This is the "class day" referred to in the notes.
3. **Attendance**: one row per student per session (present, late, absent, excused). Teacher attendance is one row per teacher per session.
4. **Assignment**: homework for a student for a session or date. Fields: type (general, Quran, other), book and page or ayah range, who proposed it (student or teacher), status (proposed, confirmed, changed, done), parent signature (who and when).
5. **Rating**: a teacher's evaluation of an assignment.

Everything else is a report or a rule built on those five tables.

### Status (2026-12-08): halaqa schedules and exception dates are built
- `halaqas`: one or more schedules per program per semester (name, meeting weekdays, start and end time, optional room and notes). A program can have several (for example Juniors Level 1-2 on Saturday and Level 3-5 on Sunday). They are edited in Settings, under Semester Management, and become read-only once the semester ends, the same rule as teachers.
- `halaqa_exceptions`: dates with no class (Eid, holidays, breaks, weather). A date range for breaks. Applies to all programs or one program. Must fall inside the semester.
- Class days are **computed**, not stored: weekdays between the semester start and end, minus exceptions (`getHalaqaSessions`). The schedule screen shows the count and the list.
- Not built yet: attaching an enrollment or teacher to a halaqa, stored sessions, attendance.

### Decisions for when sessions get stored
- Store a session row only when it is first needed (attendance taken), with a unique key of halaqa and date and a status (scheduled, held, cancelled). This lets a one-off cancellation (snow day) be recorded without editing the schedule.
- Any change to a schedule or an exception date must never rewrite sessions that already have attendance.
- The late-registration discount could later count remaining class days instead of calendar days. It is a one-function swap and should be a deliberate policy decision, because it changes what parents are charged.

---

## 5. Wishlist mapped to that structure

| Wishlist item | Needs | Notes |
|---|---|---|
| Tracking halaqaat, teacher halaqa assignment | Halaqa | First thing to build. Fixes the teacher/level mismatch. |
| Attendance | Halaqa, Session | Teacher attendance uses the same sessions. |
| Homework tracking, rating, proposing/confirming, general/Quran/other, books | Assignment, Rating | Book list is a small reference table (tajweed and Quran books). |
| Parent signature | Parent accounts, Assignment | Needs parent login (below). |
| Users: admin, teacher, student, parent | Auth and roles | Biggest change: today there is one admin-style login. Needs roles plus row-level security so a teacher sees only their halaqa and a parent only their children. |
| Messaging, emails shown as messages | Auth and roles | Start with announcements and email through Resend; an inbox of inbound email is a later project. |
| Languages | Translation layer | Do after screens stabilise. Translating moving screens wastes effort. |
| Points, star students, students needing intervention | Attendance, Ratings | Derived from data. Define the rules on paper first. |
| Teacher performance | Sessions, Attendance, Ratings | Metrics over sessions. Be careful: define what is measured before showing it to teachers. |
| Payroll | Teacher attendance, rates | Fixed monthly or per session. Needs a decision per teacher. |
| Accepting payments (in person or Stripe) | Server function, webhook | In person exists. Stripe: a Vercel function writes `payments` rows from a webhook. The ledger design already fits. |
| Testing system, performance tracking and reports | Assessments | Separate table: a test per student per level. |
| Student photo (reduced to roughly 100-200 KB) | Storage | Resize in the browser and store as a file (Supabase Storage), not inside the student row. |

### Sequencing recommendation
1. Finish the data-quality and payments work in progress (incomplete-info flags, email verification, family and late discounts).
2. Halaqa, then Session, then Attendance. The smallest set that is useful on its own.
3. Roles and teacher login, so teachers can mark attendance themselves.
4. Assignments and ratings.
5. Parent login (the verified email from the email-verification work is the natural login identity), signatures, messaging.
6. Points and reports, once there is real data.
7. Payroll, Stripe and languages in parallel when needed.

Rule of thumb: do not build a report or a points rule before the data it depends on has been collected for at least one full semester.

---

## 6. Teacher rotation (built 2026-12-08)

Teachers rotate: after a period, students must move to a different teacher, possibly mid-semester.

- **Where:** Settings, Semester Management, the semester's Teachers list, **Rotate** button per teacher. Not available once the semester has ended.
- **Unit:** a teacher and level combination (Juniors and Sisters). Brothers have no levels, so the unit is the teacher.
- **What it does, atomically (`transfer_teacher_students` in the database):**
  1. Moves every active enrollment of that teacher and level in that semester to the receiving teacher.
  2. Writes one history row per student (`enrollment_teacher_history`: from, to, effective date, reason, who).
  3. Retires the combination (`teacher_sunsets`) so it can no longer be chosen for new enrollments or semester moves.
- **Undo:** a retired combination can be reinstated. Students already moved stay where they are; they are not moved back automatically.
- **Prices do not change.** A rotation is the school's decision, so a family keeps the price it signed up for even if the new teacher has a different fee. A "re-price to the new teacher's fee" option was deliberately not built.
- **Effective date** can be backdated to the semester start but not in the future (a future rotation would need a scheduler). The student's current teacher changes immediately.
- **The receiving teacher** must be in the same program and semester, and must be assigned that level.

### For later (attendance and payroll)
Rotation history records the date a student changed teacher, but attendance and payroll need to know who actually taught each class day. When sessions are stored, record the teacher on the session itself, so a mid-semester rotation never rewrites earlier attendance or pay.
