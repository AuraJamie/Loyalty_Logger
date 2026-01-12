# Project Plan: Loyalty Logging System (MVP v2)

## 1. Objective
Create a standalone web page where a user can login and "Check In". The system must persist data, prevent daily double-dipping, and handle a "10 visits = 1 Bonus" loop. The UI must verify the state on load and animate smoothly between "Ready to Check-in" and "Checked-in" states.

## 2. Technical Stack
* **Frontend:** HTML, CSS (Transitions/Animations), Vanilla JavaScript.
* **Backend:** Firebase Authentication.
* **Database:** Cloud Firestore.

## 3. Data Structure (Firestore)
* **Collection:** `users`
* **Document ID:** `uid`
* **Fields:**
    * `visits` (Number): Current count (0-9).
    * `total_bonuses` (Number): How many times they completed a cycle.
    * `last_check_in` (String): ISO Date string (e.g., "2023-10-27").

## 4. Implementation Steps

### Step 1: Firebase Configuration
* Setup Firebase Auth and Firestore.
* Create the `firebaseConfig` object in `script.js`.

### Step 2: File Structure & HTML
* `style.css`: Needs classes for `.btn-active` (Large/Green) and `.btn-disabled` (Shrunk/Grey/Different Text) with `transition: all 0.5s ease`.
* `index.html`:
    * **Auth Section:** Login form.
    * **Dashboard Section:**
        * **Bonus Counter:** "Total Free Drinks Earned: X"
        * **Loyalty Card Display:** Visual representation of stamps (0-9).
        * **Action Container:** Contains the "Log Visit" button.

### Step 3: Logic - The "Check-in" Function
* **Function:** `claimStamp()`
* **Logic:** 1. Check if `last_check_in` === `today`. If yes, stop.
    2. **Increment Logic:**
        * `temp_visits = current_visits + 1`
        * **IF** `temp_visits` == 10:
            * `visits` = 0
            * `total_bonuses` = `current_bonuses` + 1
            * `last_check_in` = `today`
            * *Return: "Bonus Unlocked"*
        * **ELSE**:
            * `visits` = `temp_visits`
            * `last_check_in` = `today`
            * *Return: "Stamp Added"*
    3. Update Firestore.
    4. Trigger UI Animation function.

### Step 4: UI/UX - State Management
* **On Page Load:**
    * Fetch User Data.
    * **Condition:** Is `last_check_in` === `today`?
        * **YES:** Render the "Checked-in State" immediately (Small grey button, text: "Come back tomorrow").
        * **NO:** Render the "Active State" (Big clickable button).
* **On Button Click (Animation):**
    * Apply CSS class to shrink the button and change background color.
    * Change text to "Visit Logged!".
    * Animate the Loyalty Card (e.g., flash the new stamp or reset the counter).

## 5. Success Criteria
* [ ] **The Loop:** When a user is at 9 visits and clicks check-in, `visits` becomes 0 and `bonuses` becomes 1.
* [ ] **State Persistence:** Reloading the page *after* checking in shows the "shrunk/disabled" button state immediately.
* [ ] **Animation:** Clicking the button triggers a smooth visual transition (size/color) without reloading the page.
* [ ] **Day Lock:** User cannot click the button again until the date changes.