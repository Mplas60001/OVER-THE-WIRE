============================================================================================================================================================
                                                                        OVER THE WIRE
============================================================================================================================================================



* Level 1: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
* Level 2: PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
* Level 3: 7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
* Level 4: xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
* Level 5: 6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
* Level 6: pXa26xhMWaC2SvDotA4r9EgZkulOeSBW

    τα αρχεία μετριούνται σε bytes (ή c από το characters)

* **Level 7:** Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3

    η | εκτελεί εντολές τη μία μετά την άλλη (παίρνει το sdout της πρώτης και το χρησιμοποιεί ως sdin της δεύτερης)
    κάποιες εντολές δεν διαβάζουν κατευθείαν από stdin αλλά περιμένουν νταν όνομα. Σε αυτή την περίπτωση βάζω - στο όνομα (πχ file). Αντίστοιχα ισχύει και για τις εντολές που περιμένουν 	 να γράψουν κάπου κάτι και δεν έχουν σαν ντιφόλτ το stdout.
    η > παίρνει ότι έχει το sdout και το βάζει σε ένα αρχείο (>> αν δεν θέλω να διαγράψω οτιδήποτε άλλο έχει το αρχείο)

* Level 8: VR1ljMayciFxbnUokuQmJFw6QC9VKtub

    η uniq συγκρίνει κάθε γραμμή μόνο με την προηγούμενη της (οπότε αν θέλω να βρω μοναδική πρέπει να κάνω sort πρώτα το αρχείο)

* Level 9: EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
* Level 10: B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
* Level 11: pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
* Level 12: GROozWPO8QyN0mGrjUkID0WCYkZiQxrN

    αν δεν ξέρεις τι είναι κάτι τρέχεις file

* **Level 13:** qQYQiHOBPR8zR61qxYqX45quvihF2uzk

    για να συνδεθώ με key γενικά χρειάζομαι ένα private κλειδί και ένα public κλειδί. Αυτό που περνάω στον άλλο server είναι το public 	  και κρατάω το private
    το chmod έχει τρία νούμερα "xxx". Αυτά επηρεαζουν το αν μπορεί να το διαβάσει, να το αλλάξει, να το τρέξει ο ιδιοκτήτης, το group 	  και όλοι οι άλλοι
    για να κάνω κάτι copy από server σε server χρησιμοποιώ το scp
    localhost όταν θέλω να συνδεθώ στο ίδιο δίκτυο

* **Level 14:** aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
* Level 15: pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

    TCP-> αξιόπιστο UDP-> μη αξιόπιστο

* Level 16: kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V

    η | παίρνει δεδομένα μόνο από stdout
    η |& παίρνει δεδομένα από sdout και stderror
    η nc και γενικά ότι έχει να κάνει με πληροφορίες κατάστασης στέλνονται στο stderror
    οι διευθύνσεις ip της μορφής 127.x.x.x μιλάνε στο ίδιο μηχάνημα με αυτό που στέλνει

* Level 17: pWXMAZoxGC8JmDMfmT5MGEsobMM3vnj2

    μην ξεχνάς ότι η ssh θέλει και σωστά permissions

* Level 18: OQxXZjELndr90zuhOTDYBEomI0SZITXI
* Level 19: KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI

    η ssh αυτό που κάνει είναι να σου ανοίξει νέο διαδραστικό shell. Αν θέλω να κάνω πράγματα χωρίς να το ανοίξω τότε πρέπει να βάλω 	  τις εντολές που θέλω να εκτελεστούν μετά το ssh με αυτάκια ("...")

* Level 20: 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA

    daemon είναι ένα πρόγραμμα το οποίο τρέχει συνεχόμενα στο μπάκραουντ χωρίς να εμφανίζει κάποιο ui
    για να έχω πάνω από ένα session παράλληλα με το βασικό χρησιμοποιώ tmux (Ctr+b, κάτι)
    \&: Αν βάλεις αυτό το σύμβολο στο τέλος μιας εντολής, η εντολή ξεκινάει να τρέχει απευθείας στο background
    jobs: σου περιγράφει όλες τις διεργασίες που γίνονται και στο background και στο τερματικό (foreground)
    Cntr+Z: Σταματάς στιγμιαία μία διεργασία
    bg: Βάζεις μία εντολή στο background (στο background ουσιαστικά οι εντολές δεν ακούουν το stdin)
    fg: Βάζεις μία εντολή στο τερματικό (foreground)
    για να τρέξω ένα προγραμμα γράφω απλώς το όνομά του (ή το απόλυτο path του δλδ ./πρόγραμμα)
    στα γράμματα του permission (μόνο στο x πάει), το s σημαίνει setuid και πρέπει κάποια άλλη ομάδα πέρα από τον owner να έχει x για 	  να λειτουργήσει
    στο πρώτο γράμμα του permission, το d σημαίνει directory, το - αρχείο και το l link
    stdin->0, stdout->1, stderror->2
    2%&1: στείλε το 2 όπου βρίσκεται το 1 (είναι ισοδύναμο με το |&)
