This manual is for the administrators of «Ηλεκτρονικό Πρωτόκολλο ΘΗΣΕΑΣ»: the users with the role *Διαχειριστής*.

## What an administrator does

An administrator can do everything that the other roles can do: register, search, assign and print protocols. This is
described in the [user manual](User-manual).

In addition, an administrator:

- creates the user accounts and gives each user a role;
- chooses how the application works for everyone (*Ρυθμίσεις*);
- keeps the list of folders and how long their files are kept;
- designs the stamp that appears on the attached files;
- makes backups of the database and every file, and restores the application from one;
- moves closed years to the archive of old years (ΑΡΙΑΔΝΗ);
- removes old attachments, and empties the trash;
- reads the record of who did what, and the application's log.

Installing the application, the server and the mail accounts are the work of the system operator, and so is a restore
from outside the application (a new PC, a backup the page cannot read). They are described in the
[system operator's manual](System-operators-manual).

## Where the administration pages are

1. Click your name at the top right of any page. The user menu opens.
2. The menu has three groups:
   - *Διαχείριση*: *Ρυθμίσεις*, *Χρήστες*, *Αντίγραφα ασφαλείας*, *Παλαιά έτη (ΑΡΙΑΔΝΗ)*, *Αρχεία καταγραφής* and
     *Ιστορικό ενεργειών*; also *Επαφές*, if [contacts](Contacts-and-groups) are turned on.
   - *Φάκελοι και αρχεία*: *Φάκελοι και διατήρηση*, *Έλεγχοι πρωτοκόλλου*, *Εκκαθάριση* and *Κάδος*.
   - *Εκτύπωση*: *Εκτύπωση πρωτοκόλλου* and *Εκτύπωση συνημμένων* (see the user manual).
3. Click the page that you want.

At the bottom of the same menu, administrators open all three manuals, each in a new tab: *Εγχειρίδιο διαχειριστή*
(this one), *Εγχειρίδιο χρήστη* and *Εγχειρίδιο διακομιστή*. Every other user sees only *Εγχειρίδιο χρήστη*.

Only administrators see the *Διαχείριση* group and *Εκκαθάριση*. Other users see *Φάκελοι και διατήρηση* too,
but they cannot change it.

The logo and banner, the suggested folder, the senders' names and the stamp are sections of *Ρυθμίσεις*:
*Λογότυπο και banner*, *Προτεινόμενος φάκελος*, *Ονομασίες αποστολέων* and *Έντυπη σφραγίδα*.

![The user menu of an administrator, with the Διαχείριση group](https://raw.githubusercontent.com/dipelaserasmus-del/electronic_protocol/master/docs/manual/img/admin-menu.png)

## The pages of this manual

1. [Users](Users): add users, give roles, deactivate, reset a password, delete.
2. [Settings](Settings): every setting of *Ρυθμίσεις*, what it does and its default.
3. [Folders and retention](Folders-and-retention): folder codes, how long files are kept, automatic assignments, importing a list.
4. [The file stamp](The-file-stamp): design the stamp that appears on attached files.
5. [Backups](Backups): full backups of the database and every file, and the daily backup of each day's protocols and files.
6. [Clean-up of old files](Clean-up-of-old-files): move the attachments that have passed their retention to the trash.
7. [The trash](The-trash-–-Administrator): restore or delete for good the deleted protocols and attachments.
8. [Protocol checks](Protocol-checks-–-Administrator): find missing numbers, wrong dates, duplicates and protocols without a file.
9. [Action history](Action-history): who did what and when.
10. [Log files](Log-files): read the application's log when something goes wrong.
11. [Inbox and e-mail](Inbox-and-e-mail): the mail account of the Inbox, who registers e-mails, receipts and
    notifications.
12. [Suggested folder](Suggested-folder): learn from the registered protocols which folder to suggest.
13. [Senders' names](Senders-names): the proper names of senders (for example schools), for *Αρχή έκδοσης* and the search.
14. [Logo and banner](Logo-and-banner): your office's logo on every page and its banner on the first page.
15. [Old years (ΑΡΙΑΔΝΗ)](Old-years-–-ΑΡΙΑΔΝΗ-–-Administrator): write a closed year as a package for the read-only archive; open it with no
    application; detach an old year in two steps (lock and hide, then remove for good), *Επαναφορά*, *Συνέχεια*.
16. [Contacts and groups](Contacts-and-groups): schools, departments and people in groups. Optional, off until you turn it on.

## The first days after installation

Do these steps once, in this order, after the system operator gives you the application.

- [ ] **Users.** Open *Χρήστες*. Check that every person who works with the protocol has an account, the correct role,
  and *Ενεργός* ticked. Add the missing users. See [Users](Users).
- [ ] **A second administrator.** Give the role *Διαχειριστής* to a second person you trust. If you are away or
  forget your password, that person can help.
- [ ] **Settings.** Open *Ρυθμίσεις*. Write the name of your school or office in *Υπηρεσία/Οργανισμός*. Check
  *Αρίθμηση και έλεγχοι* (the active year), *Δικαιώματα* and the *E-mail* sections. See [Settings](Settings).
- [ ] **Folders.** Open *Φάκελοι και διατήρηση*. Check the folder codes and how long the files of each folder are kept
  (*Διατήρηση*). Import your folder list if you have one in a spreadsheet. See [Folders and retention](Folders-and-retention).
- [ ] **Stamp.** Open *Ρυθμίσεις* → *Έντυπη σφραγίδα*. Check the text and the place of the stamp. See [The file stamp](The-file-stamp).
- [ ] **Backups.** In *Ρυθμίσεις* → *Αντίγραφα ασφαλείας* turn on *Προγραμματισμένο πλήρες αντίγραφο*: the full
  backups are what the application is restored from. With the system operator, choose *Φάκελος για τα αντίγραφα* on
  another disk, and check *Ωράριο λειτουργίας* (the days and hours people work). Turn on *Ημερήσιο αντίγραφο ασφαλείας*
  too if you want each day's protocols and files in a folder you can read and print. Then open *Αντίγραφα ασφαλείας*,
  click *Πλήρες αντίγραφο τώρα*, wait for *Ολοκληρώθηκε*, click *Έλεγχος*, and check the e-mail you receive. See
  [Backups](Backups).
- [ ] **A test.** Register one protocol, open its attached file, and check the stamp. Then look at it in
  *Ιστορικό ενεργειών*. See [Action history](Action-history).

## See also

- [User manual](User-manual): everyday use (registering, searching, printing).
- [System operator's manual](System-operators-manual): installing and running the server.
