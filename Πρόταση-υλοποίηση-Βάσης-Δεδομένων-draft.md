To Breezing forms έχει την λογική (νομίζω:
-Form 
--FormInstance
---Εγγραφή φόρμας
Αν κατάλαβα καλά η Form αποθηκεύει το template και η κάθε καταχώρηση στην φόρμα πάει πακέτο με μια εγγραφή FormInstance


***

Αρχικά προτείνω κάπου να αποθηκεύουμε αυτά:
Form table (περιέχει την φόρμα που θα φτιάξει ο υπάλληλος:
Περιέχει τουλάχιστον πεδία
* form_id
* research_status_id (eg completed, running ,aborted, cancelled, reviewing results,draft,ready_for_publishing)
* owner_id
* owner_name
* apeythynetai_se_id (λίστα με τα id,username ,school_id, mails, mail@gym* ??? οι οποιοί θα έχουν πρόσβαση για συμπληρωση (πχ μόνο γυμνασία, υπηρεσίες με τα id που θα δηλώσει ο δημιουργός της φόρμας) -Η ιδέα είναι να τσεκάρουμε τα credentials με την κεντρική βάση του υπηπουργείου για να αφήσουμε τον user να μπει
* ypourgiki_apofasi_id (Βάση που εγγράφου γίνεται αυτή η φόρμα)
* access_level_results  : Επίπεδο ασφαλείας (τι επίπεδο θα έχει κάποιος για να μπορεσει να δει τα δεδομένα (px public, διευθυντές σχολείων, εκπαιδευτικοι κτλ...) Ο υπάλληλος θα μπορεί να βάλει σαν μέγιστο το δικό του επίπεδο (οι πιο πάνω απο αυτό εννοείται ότι θα μπορούν να δουν την φόρμα και τα δεδομένα της)
* access_level_form : Επίπεδο ασφαλείας για να δεί κάποιος και ίσως να αλλάξει την φόρμα (?)

* last_modified
* last_modified_by_user (ta last modified θα μπορούσαμε να τα έχουμε και σε log αρχείο ή table)
* deleted :true/false

