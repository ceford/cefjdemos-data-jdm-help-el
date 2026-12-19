<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Patch_Tester_Options",
    "title": "\u0395\u03c0\u03b9\u03bb\u03bf\u03b3\u03ad\u03c2 \u0395\u03bb\u03b5\u03b3\u03ba\u03c4\u03ae \u0395\u03bd\u03b7\u03bc\u03b5\u03c1\u03ce\u03c3\u03b5\u03c9\u03bd \u039a\u03ce\u03b4\u03b9\u03ba\u03b1",
    "description": " ",
    "author": ""
}
-->

## Περιγραφή

Το *Joomla! Patch Tester* χρησιμοποιείται από τους Ελεγκτές για να ελέγχουν ότι οι ενημερώσεις κώδικα που δημιουργούνται από τους Προγραμματιστές κάνουν πράγματι αυτό που πρέπει να κάνουν, χωρίς ανεπιθύμητες παρενέργειες. Η σελίδα *Επιλογές* χρησιμοποιείται για τη ρύθμιση της σύνδεσης με το GitHub.

### Κοινά στοιχεία

Ορισμένα στοιχεία αυτής της σελίδας καλύπτονται σε ξεχωριστά άρθρα βοήθειας:

* [Γραμμές εργαλείων](jdocmanual?article=help/common-elements/toolbars).
* [Η καρτέλα δικαιωμάτων](jdocmanual?article=help/common-elements/edit-permissions).

Περισσότερες πληροφορίες: [Ένας οδηγός για αρχάριους σχετικά με τον έλεγχο σφαλμάτων του Joomla](https://brian.teeman.net/joomla/873-a-dummies-guide-to-joomla-bug-testing)

## Τρόπος πρόσβασης

- Επιλέξτε **Components → Patch Tester** από το μενού διαχείρισης.
  - Επιλέξτε το κουμπί *Επιλογές* στη γραμμή εργαλείων.

## Στιγμιότυπο οθόνης

![Φόρμα επιλογών του Patchtester](../../../el/images/joomla-patchtester/patchtester-options/01-github-repository-tab.png)

## Πεδία φόρμας

### Καρτέλα αποθετηρίου GitHub

- **Αποθετήριο GitHub** Η προεπιλογή είναι `Joomla! CMS`. Χρησιμοποιήστε την.

### Καρτέλα ελέγχου ταυτότητας Github

Χρειάζεστε έναν λογαριασμό Github και ένα διακριτικό Github. Όλα δωρεάν — δείτε την καρτέλα ελέγχου ταυτότητας GitHub για λεπτομέρειες.

![Καρτέλα ελέγχου ταυτότητας Github στις επιλογές του Patchtester](../../../el/images/joomla-patchtester/patchtester-options/02-github-authentication-tab.png)

- **Μέθοδος ελέγχου ταυτότητας GitHub** Επιλέξτε τη μέθοδο διακριτικού. Η μέθοδος διαπιστευτηρίων δεν θα λειτουργεί από τον Σεπτέμβριο του 2020.
- **Διακριτικό GitHub** Επικολλήστε το διακριτικό που λάβατε από το GitHub.

### Καρτέλα ρυθμίσεων διακομιστή CI

Αυτές οι ρυθμίσεις χρησιμοποιούνται για αυτοματοποιημένες δοκιμές. Χρησιμοποιήστε τις προεπιλεγμένες ρυθμίσεις για μη αυτόματες δοκιμές.

![Καρτέλα ρυθμίσεων διακομιστή CI GitHub στις επιλογές του Patchtester](../../../el/images/joomla-patchtester/patchtester-options/03-ci-server-settings-tab.png)

- **Διεύθυνση διακομιστή CI** Προεπιλογή: `https://ci.joomla.org`
- **Εναλλαγή ενσωμάτωσης CI** Προεπιλογή: Απενεργοποιημένη

*Μεταφράστηκε από το openai.com*