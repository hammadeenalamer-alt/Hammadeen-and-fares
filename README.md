# 📸 Yearbook Studio — an OpenCV Image Editor

**NAS · Grade 11 IT · End-of-Semester Project · Mr. Munir M. Amer**

> **Our editor helps the school yearbook team turn raw student photos into clean, captioned, matching yearbook portraits.**

Yearbook photos come from many phones and cameras. They have different sizes, lighting and framing. Yearbook Studio is a numbered text menu in Python that loads a photo, applies edits, shows a preview and saves a finished portrait. It never overwrites the original.

---

## 👥 Team

| Member | Role |
|---|---|
| **Fares Khawari** | Team lead: menu, loading, error handling, preview, save and the preset |
| **Mohammad Al Amer** | The **Crop Portrait** and **Brightness & Contrast** edits, plus number input checking |
| **Mohammad and Fares** | The **Name Caption** and **School Border** edits |

---

## 🛠️ Our Four Edits

| # | Menu name | Type | What it does | OpenCV used |
|---|---|---|---|---|
| 1 | **Crop Portrait** | Framing | Crops the centre of the photo to a 4:5 portrait shape, then resizes it to the width the user chooses | slicing, `cv2.resize` |
| 2 | **Brightness & Contrast** | Colour / brightness | Makes dark or dull photos brighter and clearer. The user enters a brightness value | `cv2.convertScaleAbs` |
| 3 | **Name Caption** | Annotation | Adds a dark bar at the bottom with the student's name typed by the user | `cv2.rectangle`, `cv2.putText` |
| 4 | **School Border** | Our choice | Adds a coloured frame around the photo so every portrait matches | `cv2.copyMakeBorder` |

### 🎚️ Adjustable settings
The user types these values when they choose an edit:
- **Portrait width** in pixels (default `400`). Used by *Crop Portrait*.
- **Brightness** from `-100` to `100` (default `30`). Used by *Brightness & Contrast*.
- **Caption text**, such as the student's name. Used by *Name Caption*.

### ⭐ Preset: "Yearbook Portrait"
One menu choice runs four edits in this order. Each edit uses the result of the one before it:

```
Crop Portrait  →  Brightness & Contrast  →  School Border  →  Name Caption
```

---

## 📋 Task Division

| Task | File / function | Owner |
|---|---|---|
| Main menu loop and "current image" | `main.py` → `main()`, `show_menu()` | Abdul Razak |
| Load image and handle a wrong filename | `main.py` → `load_image()` | Abdul Razak |
| Handle an invalid menu choice | `main.py` → `main()` | Abdul Razak |
| Preview the edited image | `main.py` → `preview_image()` | Abdul Razak |
| Save under a new filename | `main.py` → `save_image()` | Abdul Razak |
| Preset "Yearbook Portrait" | `main.py` → `yearbook_preset()` | Abdul Razak |
| Edit 1: Crop Portrait | `editor.py` → `crop_portrait()` | Sayyid Yusuf |
| Edit 2: Brightness & Contrast | `editor.py` → `adjust_brightness()` | Sayyid Yusuf |
| Check that typed numbers are valid | `editor.py` → `ask_number()` | Sayyid Yusuf |
| Edit 3: Name Caption | `editor.py` → `add_caption()` | Shamlan |
| Edit 4: School Border | `editor.py` → `add_border()` | Shamlan |
| Sample photos and outputs | `inputs/`, `outputs/` | Shamlan |
| README writing and updates | `README.md` | Everyone |
| Tests 1–5 and recording results | `README.md` | Everyone (see the test table) |

**GitHub rules for our team**
1. Run `git pull` **before** you start coding.
2. Only change the file or function you own.
3. Use clear commit messages, for example `Add caption input` or `Fix wrong filename loop`.
4. Each person commits and pushes from **their own** GitHub account.

---

## 📁 Project Structure

```
yearbook-studio/
├── main.py          # menu, loading, preset, preview, save
├── editor.py        # one function per edit
├── README.md
├── inputs/
│   ├── portrait.jpg     # sample photo 1 (portrait)
│   └── landscape.jpg    # sample photo 2 (landscape)
└── outputs/
    ├── preview.jpg               # latest preview
    ├── portrait_yearbook.jpg     # preset result
    └── landscape_*.jpg           # single-edit results
```

---

## ⚙️ Setup

1. Install **Python 3.9 or newer**.
2. Clone the repository:
   ```bash
   git clone <our-repo-link>
   cd yearbook-studio
   ```
3. Install OpenCV:
   ```bash
   pip install opencv-python
   ```

## ▶️ How to Run

```bash
python main.py
```

1. Type the photo's filename, for example `inputs/portrait.jpg`. If the file can't be found, the program says so and asks you again.
2. Choose a menu number and press **Enter**.
3. Type a value when asked (width, brightness or caption).
4. Choose **6** to preview your work. The preview opens in a window and is also saved as `outputs/preview.jpg`.
5. Choose **7** to save. Type a new name, such as `ali_yearbook.jpg`. The file goes into `outputs/` and your original photo is not changed.

### Menu

```
===== YEARBOOK STUDIO =====
1. Crop Portrait            (set width)
2. Brightness & Contrast    (set brightness)
3. Name Caption             (type the name)
4. School Border
5. ⭐ Yearbook Portrait preset (1 → 2 → 4 → 3)
6. Preview current image
7. Save as new file
8. Undo all edits (back to original)
9. Exit
Choose an option (1-9):
```

Each edit builds on the current image, so choosing 1 and then 3 gives a cropped photo **with** a caption.
If you type something that is not 1–9, the program explains the problem and shows the menu again.

---

## 🧪 Test Results

| # | Test | What we tried | What we expected | What happened | Tested by |
|---|---|---|---|---|---|
| 1 | Portrait photo | Loaded `inputs/portrait.jpg` and ran option 5 (preset) with the caption "Sara Ahmed" | The output is cropped, brighter, has a border **and** a caption | _Fill in after testing_ | Abdul Razak |
| 2 | Landscape photo | Loaded `inputs/landscape.jpg` and ran options 1, 2, 3 and 4 one at a time, saving after each | Four saved files, each showing only its own edit | _Fill in after testing_ | Shamlan |
| 3 | Different setting | Ran Brightness with `20`, saved, reset, ran it again with `80` and saved | The second output is clearly brighter than the first | _Fill in after testing_ | Sayyid Yusuf |
| 4 | Missing image | Typed `inputs/nophoto.jpg` | A message says the image can't be opened and asks for the filename again | _Fill in after testing_ | Abdul Razak |
| 5 | Invalid choice | Typed `12`, then `hello`, then `6` | An error message for `12` and `hello`, then the preview opens | _Fill in after testing_ | Shamlan |

> If a test fails, we fix the code, run the test again and write the new result here.

---

## 🖼️ Sample Results

| Original | Edited |
|---|---|
| `inputs/portrait.jpg` | `outputs/portrait_yearbook.jpg` (preset) |
| `inputs/landscape.jpg` | `outputs/landscape_crop.jpg`, `outputs/landscape_bright.jpg`, `outputs/landscape_caption.jpg`, `outputs/landscape_border.jpg` |

---

## 🤝 Team Contributions

| Member | What they built | Explains in the demo |
|---|---|---|
| **Abdul Razak** | Menu loop, current-image state, `load_image()` with a retry loop, invalid-choice handling, preview, save, Yearbook preset | How the preset passes each result to the next edit, and how errors are handled |
| **Sayyid Yusuf** | `crop_portrait()`, `adjust_brightness()`, `ask_number()` input checking | How the crop keeps a 4:5 shape and how brightness changes pixel values |
| **Shamlan** | `add_caption()`, `add_border()`, sample photos and outputs | How the caption bar, text and border are drawn |

---

## 🎤 Demo Plan (2 minutes)

1. **Abdul Razak** opens a photo and runs the **Yearbook Portrait** preset, then types a wrong filename to show the error handling.
2. **Sayyid Yusuf** changes the brightness setting and shows the difference.
3. **Shamlan** adds a new caption and **saves** the photo, then opens it from `outputs/`.
4. Each member explains one piece of code they wrote.

---

## ✅ Submission Checklist

- [ ] `main.py` and `editor.py`
- [ ] Two sample photos in `inputs/` and their edited outputs in `outputs/`
- [ ] Setup and run instructions
- [ ] All five test results filled in
- [ ] Team contributions table complete
- [ ] Repository opens for Mr. Amer, and the link is submitted
