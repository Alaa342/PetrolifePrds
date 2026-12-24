# Open Questions: Stations for Service Provider Sub-users

**For:** Project manager
**From:** Backend team
**Date:** 2026-12-20
**Status:** Waiting for decisions

## Background

A service provider has a **main account** (the owner) and can add **sub-users** (staff). A sub-user can only do what their **job role** allows. They also only work on **their own stations**: the stations the main account assigned to them.

The job roles have these permissions for the Stations page:

| Permission | Arabic |
|---|---|
| Stations view | الاطلاع على المحطات |
| Add station | إضافة |
| Edit station | تعديل |
| Delete station | حذف |
| Archive station | أرشفة |
| Archive log | سجل الأرشفة |
| Pause temporarily | إيقاف مؤقت |
| Download | تنزيل |

Today only the main account can manage stations. Before we open the station screens to sub-users, we need the decisions below. Each question gives an example and the options we see. Please pick an option, or write your own answer.

**Already decided:**
- **Pausing and resuming a station** is its own action, and needs **Pause temporarily**. It doesn't need Edit.
- A sub-user always sees **only their own active stations**. A paused or deleted station gives them nothing.
- **A station a sub-user creates becomes one of their stations automatically.**

---

## A. Creating a station

### Q1. Does "Add station" include the new station's working hours?

**Today, creating a station takes several steps:**
1. **Create:** name, city, address, services and prices.
2. **Then:** add the working hours (shifts), or switch on "Always open".

Step 2 is done on the **edit** screens. A new station with no working hours is **closed** and gets **no orders**.

> **Example:** Sara's job role has **Add station** but not **Edit station**. She creates "Riyadh North", then tries to set its hours (Sunday to Thursday, 06:00–23:00).

- **A. (We recommend this.) Add covers the whole creation.** Sara sets the first working hours and "Always open" **while creating** the station, in the same step. Changing them **later** needs **Edit station**.
- **B. Hours are always editing.** Sara can't set hours without **Edit station**. Anyone who adds stations should also be given Edit, otherwise the stations they create stay closed.

We recommend **A**: someone who is allowed to create a station should be able to create a station that works.

### Q2. Can a station be created without any working hours?

> **Example:** Sara creates "Riyadh North" and leaves the working hours empty. Today the station is created, but it is closed and gets no orders until hours are set.

- **A.** Yes, allowed, as today. The station stays closed until hours are added.
- **B.** No. Creating a station must include working hours or "Always open", so a new station is never closed by mistake.

### Q3. ~~Does a station that a sub-user creates become one of their stations?~~

**Decided (2026-12-20):** yes, automatically.

---

## B. Changing a station

### Q4. Which permission is needed to change a station's working hours and "Always open"?

> **Example:** Omar has **Edit station** for his station Jeddah. He wants to add a Friday shift, or switch Jeddah to "Always open".

- **A.** Edit station.
- **B.** Something else (please say which).

### Q5. Which permission is needed to change a station's services and prices?

> **Example:** Omar wants to change Jeddah's price for Petrol 95 from 2.33 to 2.40, or stop offering Diesel at Jeddah.

- **A.** Edit station.
- **B.** Something else (please say which).

---

## C. Deleting a station and the archive log

### Q6. When a sub-user deletes a station, where can they move its workers and prices?

When a station is deleted, its workers and prices can be **moved to another station**.

> **Example:** Sara (stations: Riyadh and Jeddah) deletes Riyadh. She wants to move Riyadh's workers to **Dammam**, which is a station of the company but **not one of hers**.

- **A.** Only to one of **her own** stations (Jeddah).
- **B.** To any station of the company.

### Q7. Which deleted stations does a sub-user see in the archive log?

The archive log lists **deleted** stations that had orders. A sub-user normally only sees their own active stations, and a deleted station is never active. If we applied that rule here, the archive log would **always be empty** for sub-users.

> **Example:** Sara has **Archive log**. Riyadh was hers and was deleted last month. Dammam was never hers and was deleted too. What does Sara see?

- **A.** All of the company's deleted stations (Riyadh and Dammam).
- **B.** Only the deleted stations that were hers before they were deleted (Riyadh).

### Q8. What is "Archive station"? Is it the same as "Delete station"?

The permission list has both **Archive station** and **Delete station**, but the product has only one action: **delete**. The archive log shows deleted stations.

- **A.** They are the same action. One of the two permissions should be removed.
- **B.** They are different. Please describe what archiving a station does.

---

## D. Workers and download

### Q9. Which permission lets a sub-user move workers from one station to another?

> **Example:** Omar wants to move the worker Ali from Jeddah to Riyadh.

- **A.** **Edit worker** (Workers page).
- **B.** **Edit station** (Stations page).
- **C.** Both.

Also: may Omar move workers **only between his own stations**? (Yes / No)

### Q10. What does "Download" on the Stations page download?

There's no station download in the product today.

- What file format do you want: **Excel** or **CSV**?
- Which **columns**? For example: name, city, address, status (active or paused), always open, services and prices, number of workers, creation date.
- Which **language** should the column headers be in?

---

## Summary

| # | Question | Options |
|---|---|---|
| 1 | Does "Add station" include the new station's first working hours? | A (recommended) / B |
| 2 | Can a station be created without working hours? | A / B |
| 3 | Does a station a sub-user creates become theirs automatically? | **Decided: yes** |
| 4 | Which permission changes working hours and "Always open"? | A / B |
| 5 | Which permission changes services and prices? | A / B |
| 6 | When deleting, can workers and prices be moved only to the sub-user's own stations? | A / B |
| 7 | Which deleted stations does a sub-user see in the archive log? | A / B |
| 8 | Is "Archive station" the same as "Delete station"? | A / B |
| 9 | Which permission moves workers between stations? Only between their own stations? | A / B / C, Yes / No |
| 10 | Station download: format, columns, language | open |

<!-- Backend reference (not for the project manager): Q1–2 → P007/P009 (create flow), Q3 → P007 Q5, Q4 → P009 Q2, Q5 → P008 Q4, Q6 → P011 (new), Q7 → P011 Q7, Q8 → P011 Q1, Q9 → P015 Q1, Q10 → P012 Q3. -->
