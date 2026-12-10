# Head of Division guide

**For Heads of Division.** This guide covers:

- setting up Smart Register for a Head of Division (HoD);
- importing your instructors' registers;
- what each part of the **Division** section shows;
- exporting signed Student Affairs mark sheets for a whole semester.

> The screenshots in this guide use made-up test data. No real student
> appears in them.

## 1. Set up the app for a Head of Division

Install Smart Register first if you haven't already: see
[INSTALL.md](INSTALL.md).

Open **Settings** at the bottom left.

![The Settings link at the bottom of the left sidebar.](docs/images/common-settings-sidebar.png)

### Choose Head of Division mode

Under **Mode**, click **Head of Division**. A new **Division** item
appears in the left sidebar.

![The Mode setting with Head of Division selected.](docs/images/hod-1-mode.png)

### Add your signature

Scroll to **Instructor signature**. This is the signature printed on the
**Head of Division** line of every mark sheet you export. Do one of these:

- **Upload a scanned signature** with **Choose image...** (a PNG with a
  transparent background looks best).
- **Type your initial and surname**, for example `C. Example`. The app
  prints it in a handwriting-style font.

![The signature setting. Type your signature or upload an image.](docs/images/hod-2-signature.png)

## 2. Import your instructors' registers

Each instructor uploads one file ending in `.smartreg-share` to the
division's Teams folder. Their steps are in
[Sending your register to your Head of Division](SEND-TO-HOD.md).

### Download the files from Teams

1. In Microsoft Teams, open the **Electrical Engineering** team, then the
   **Course Registers** channel.
2. Click **Shared** (or **Files**) at the top of the channel.
3. Open **!! Course Registers, Semester 1, 2026-2027**, then **!! Smart Registers Files !!**.
4. Tick the circle beside each file you want, or tick the box at the top
   of the list to select them all.
5. Click **Download**. The files go to your **Downloads** folder.

When you download several files at once, Teams puts them in a single
`.zip` file. Right-click it, choose **Extract All**, then **Extract**.

Don't open a `.smartreg-share` file from Teams, because Teams can't show
it. Download it, then import it into Smart Register.

### Import them

Click **Division** in the sidebar, then **Import instructor data** at the
top right.

![The Division page before any import. Click "Import instructor data".](docs/images/hod-3-division-empty.png)

Pick the files in your Downloads folder. You can select several at once:
hold **Ctrl** and click each one.

A review window lists every file. Check the names, untick any you don't
want, then click **Import**.

![The import review window. Click Import.](docs/images/hod-4-review.png)

If an instructor sends a newer file later, import it the same way. It is
marked **Replaces existing** and updates that instructor in place.

## 3. The Division section

### Overview

The **Overview** tab adds up every instructor you have imported:

- instructors, classes and students;
- average attendance;
- students at risk (click **See who and why** for the list);
- the top students.

Below the totals is one card per instructor. Each card shows:

- **Register as of**: the date the instructor made the file;
- **Last class marked**: the last day they took attendance;
- **Imported**: when you imported it.

An **Out of date** tag means the file is more than 14 days old during
the semester. Ask that instructor for a fresh one.

![The Overview tab with totals and one card per instructor. One card shows the Out of date tag.](docs/images/hod-5-overview.png)

The **Electrical Engineering / All classes** switch at the top right
chooses whether the totals cover only your division's programmes or
every class.

### Look at one instructor's register

Click an instructor's card to open their register exactly as they see it:

- Today;
- classes;
- attendance;
- marks;
- statistics.

A banner at the top reminds you it is **read-only**. Nothing you do here
changes their data or yours.

Click **Exit viewing** at the top right to return to your own data. You
can also switch instructors from the **Viewing** menu at the top of the
sidebar.

![Viewing an instructor's register read-only. The banner and the Exit viewing button are at the top.](docs/images/hod-7-viewing.png)

### Statistics, Timetables and Reports

- **Statistics** shows pass rates, marks and attendance trends across the
  division. You can filter them by programme, instructor or course.
- **Timetables** imports instructor timetables from a PDF.
- **Reports** writes a plain-English division report for a period and
  programme. You can copy it as text or save it as a PDF. Mark sheet
  export lives here too.

![The Reports tab. Export mark sheets is next to Copy text and Save as PDF.](docs/images/hod-8-reports.png)

## 4. Export Student Affairs mark sheets

Go to **Division › Reports** and click **Export mark sheets**.

1. **Semester** is set to the current semester. Change it if you need a
   different one.
2. Every instructor with classes that semester is listed with their
   **Register as of** date and any **Out of date** tag. Untick an
   instructor or a single class to leave it out.
3. Click **Export *N* sheets** and choose a folder.

![The Export Student Affairs mark sheets window. The semester is at the top, the instructors and classes are below, and the Export button is at the bottom.](docs/images/hod-9-mark-sheets.png)

The app makes one PDF per class, named the way the office files them:
course code, course name, class and academic year, for example
`EWIR-1133, Wiring Regulations, EW-1, 2026-2027.pdf`. The PDFs go in a
folder named after the semester, with a folder per instructor inside it. A summary tells you how
many sheets were saved. Click **Open folder** to see them.

![The export summary: 18 of 18 sheets saved, with an Open folder button.](docs/images/hod-10-saved.png)

### What a mark sheet looks like

The sheet follows the Division of Student Services form
SJPI06042025-SA12A. It lists the class's students with these columns:

- student number;
- semester mark;
- semester grade;
- number of absences;
- number of lates.

It is signed on one line at the bottom:

- **Instructor**: the instructor's own signature, from the file they sent
  you.
- **Sign as seen**: your signature, from your Settings, above the words
  Head of Division.

![A finished mark sheet for one class, signed by the instructor and the Head of Division at the bottom.](docs/images/hod-11-sample-sheet.png)

![Close-up of the signature line: Instructor, then Sign as seen for the Head of Division.](docs/images/hod-12-signatures.png)

If your signature is missing, the export window warns you, and the Sign as
seen line comes out blank. Add it in **Settings › Instructor
signature**, then export again.

If an instructor's line is blank, they had no signature saved when they
made their file. Ask them to add one in Settings and send you a new file.

## Questions

- **Can I change an instructor's marks?** No. Imported registers are
  read-only. The instructor makes changes in their own app and sends a new
  file.
- **Does importing touch my own classes?** No. Your own register and the
  imported ones are kept apart.
- **How do I try this before the real files arrive?** On the Division page
  click **Add demo data**. It loads made-up instructors for the current
  semester. **Remove demo data** takes them away again.
