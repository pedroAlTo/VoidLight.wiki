# Getting Started

This page helps you get VoidLight running and ready for your first session.

## Requirements

- A modern desktop browser:
  - Chrome, Firefox, Edge or Safari
- JavaScript enabled
- Optional but recommended: a simple local web server

VoidLight is a static app: just HTML + CSS + JS. No backend.

## Installation (Local Files)

If you downloaded the project as a ZIP or cloned it from GitHub:

1. Place all files in a folder, e.g. `VoidLight/`:
   - `index.html`
   - `app.js`
   - `styles.css`
   - `VoidLight_Companion_Universal.html`
   - Documentation files (`README.md`, `docs/VoidLight_User_Guide.md`, etc.)

2. Option A – Open directly
   - Double-click `index.html` to open it in your browser.
   - If your browser allows local file features, you can use VoidLight directly.

3. Option B – Use a local server (recommended)
   - From the `VoidLight/` folder, run one of:

     ```
     # Python 3
     python -m http.server 8000

     # Node (npx)
     npx serve .
     ```

   - Open `http://localhost:8000/index.html` in your browser.

## Starting a New Campaign

1. Open `index.html` in the browser.
2. On the **Campaign Selection** screen choose:
   - **New Campaign** – blank template.
   - **Browse Campaigns** – built-in examples.
   - **Tutorial** – in-app guide to the main features.
3. Set your session/campaign name in the header field.

## Basic Workflow for Your First Session

1. **Add Player Characters**
   - Go to **Players** → **Add Player**.
   - Fill in:
     - Name + subtitle (role/species)
     - HP, Stress, Hope
     - Armor thresholds and slots
     - Evasion
     - Optional description

2. **Add NPCs and Monsters**
   - Use the **NPCs** and **Monsters** tabs.
   - Set stats, abilities, keeper notes, and decide which ones are hidden.

3. **Create Scenes**
   - Go to **Scenes** → **Add Scene**.
   - Define:
     - Name + location
     - Atmosphere (read-aloud text)
     - Objectives, key rolls, NPCs present
     - Possible outcomes
     - Keeper tips

4. **Add Clocks**
   - Go to **Clocks**.
   - Create named clocks with 4/6/8 segments.
   - Use the controls to fill/reset segments as the story advances.

5. **Use the Dice Tab**
   - Use the Duality roller for Hope/Fear results.
   - Use the d20 and damage dice as needed.
   - Refer to the quick reference table for difficulty and outcome meanings.

6. **Save Your Progress**
   - Use **Save** to export a JSON copy of the campaign.
   - Use **Load** to restore it next session.

## Next Steps

Once you’re comfortable with the basics, go to the [User Guide](./User-Guide) for:

- Environment systems (macro/micro).
- Bestiary and equipment reference.
- Template campaigns and partial import/export.
