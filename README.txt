SimplePractice to Spruce converter
==================================

USE IT FROM A LINK
https://davidebeaman.github.io/simplepractice-to-spruce/
The link opens the same converter. The CSV you pick is still processed only in your browser and is never uploaded.

HOW TO USE
1. In SimplePractice, export the client list as CSV (one physician's list or the whole roster).
2. Double-click "SimplePractice to Spruce.html". It opens in your web browser (Edge, Chrome, Safari, etc.).
3. Drag the CSV onto the box, or click the box and pick the file. You can add several files at once;
   they're merged into one import and duplicates are combined.
4. Read the summary and any yellow warnings. Untick a status (e.g. Inactive) to leave those patients out.
5. Click "Download Spruce CSV". The file goes to your Downloads folder, named spruce_import_<name>_<date>.csv.
6. In Spruce: Contacts > Import Contacts, and upload that file.

Nothing is installed and nothing goes online. The page is locked so it can't contact the internet,
so patient data stays on this computer. It works on Windows and Mac.

PHYSICIAN TAGS
Each patient is tagged with their SimplePractice "Primary clinician", using the first name:
  David Beaman -> David     Cara ... -> Cara     Christopher ... -> Chris
Patients with no clinician are tagged "Unassigned" and listed in the warnings so you can fix them.

WHAT GETS IMPORTED
Name (split into first / middle / last), email, phone (formatted as (555) 555-5555), category "patient",
and the tag. If the export includes date of birth or sex, those are filled in too. Address, insurance and
appointment dates aren't imported, because Spruce's template has no columns for them.
The output matches Spruce's template: same columns and order, plain ASCII, Windows line endings. The one
deliberate difference is the phone column, "phone|mobile" instead of "phone|home", so numbers are textable.
Accented names are converted to plain letters (Jose instead of José) to match that template.

SETTINGS (optional)
Open the .html file in Notepad and look for "SETTINGS" near the top of the script:
  TAG_OVERRIDES   change a clinician's tag, or add a nickname (e.g. "Christopher": "Chris")
  UNASSIGNED_TAG  tag used when a patient has no clinician
  PHONE_COLUMN    "phone|mobile" (default, so patients can be texted) or "phone|home" (the column
                  name in Spruce's sample template)
Save the file and reload the page.

NOTE ON RE-IMPORTING
If you import each physician's list now and the full roster later, the same patients will appear in
both files. Check whether Spruce updates matching contacts or creates duplicates before uploading the full
roster; if it duplicates, import only patients added since the last import.
