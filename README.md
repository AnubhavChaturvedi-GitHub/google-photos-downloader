<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/banner-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/banner-light-phone.svg">
  <img alt="Sheet to Folder: From sheet to folder. Give it a list of Google Drive links. It downloads every file and gives it the right name." src=".github/readme/banner-light.svg" width="100%">
</picture>

<img alt="Python" src=".github/readme/pill-python.svg" height="26"> <img alt="A window, no commands" src=".github/readme/pill-a-window-no-commands.svg" height="26"> <img alt="CSV and Excel" src=".github/readme/pill-csv-and-excel.svg" height="26"> <img alt="No sign-in" src=".github/readme/pill-no-sign-in.svg" height="26">

You collected 200 photos with a form, and now you have a sheet with 200 links. Do not click 200 times.

> **About the name:** this works with **Google Drive** links, not with share links from Google Photos.

## Start

```bash
git clone https://github.com/AnubhavChaturvedi-GitHub/google-photos-downloader.git
cd google-photos-downloader
pip install requests pandas openpyxl && python auto.py
```

A window opens. Choose the sheet, choose a folder, press start.

## Your sheet

| Name | Photo link |
|:--|:--|
| Asha | `https://drive.google.com/open?id=...` |
| Ravi | `https://drive.google.com/file/d/.../view` |

The first title must contain the word "name". The second must contain "url", "link", "drive" or "photo".

## How it works

<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/how-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/how-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/how-light-phone.svg">
  <img alt="How it works: 1. Your sheet: One column with names, one with Google Drive links. 2. It finds them: Looks for the columns by their titles. 3. It downloads: 3 at a time. You can choose 1 to 10. 4. A report: A CSV says which file worked and which did not." src=".github/readme/how-light.svg" width="100%">
</picture>

## Good to know

- **Each file must be shared with "Anyone with the link".** A private file gives you a Google sign-in page, and it is saved as if it were the photo. Open a few files and look.
- Give every row its own name. Two rows with the same name write to the same file.
- Starting again downloads everything again. There is no memory of the last run.
- The stop button does not stop downloads that are already running.
- If Python says `No module named '_tkinter'`, your Python has no window support. With Homebrew: `brew install python-tk`.

There is no licence file yet. If you want to use the code in your own work, please ask in an issue.

---

<sub>The disc on top is a row of still drawings and one line of CSS. <a href="https://github.com/AnubhavChaturvedi-GitHub">See how it moves</a>. Made by Anubhav Chaturvedi in Bengaluru, India · <a href="https://www.youtube.com/@NetHyTech">YouTube</a> · <a href="https://www.linkedin.com/in/anubhav-chaturvedi-/">LinkedIn</a></sub>
