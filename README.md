# Rooting-Android-tp

<img width="383" height="87" alt="1" src="https://github.com/user-attachments/assets/ca687250-acac-4d81-aa9e-ae5c8fda70b5" />
La commande adb devices liste les appareils connectés. Le résultat montre qu’un appareil avec l’identifiant YDGAE6AMZPV4L7AM est bien reconnu et en état device, prêt à recevoir des commandes ADB. C’est la vérification initiale de la connexion.


<img width="330" height="87" alt="2" src="https://github.com/user-attachments/assets/938d0b7e-8c38-4bec-a39d-442ab5fb6ce3" />

L’installation de l’APK app-debug.apk via adb install a réussi (Success). L’application de débogage est donc maintenant présente sur l’appareil, prête à être exécutée ou analysée.

<img width="446" height="77" alt="3" src="https://github.com/user-attachments/assets/0a70a943-380b-4296-b241-576354094f97" />

La propriété ro.boot.verifiedbootstate retourne green. Cela signifie que le bootloader est déverrouillé ou que l’intégrité du système de boot est vérifiée et conforme (état “vert”). C’est un indicateur du niveau de sécurité du démarrage.


<img width="553" height="287" alt="4" src="https://github.com/user-attachments/assets/9c3f35bd-d60e-4dc6-b76f-77cde2b92a67" />

adb shell id affiche les privilèges du shell (utilisateur shell, groupes variés dont réseau et stockage).

ro.boot.veritymode est enforcing : dm-verity est actif, vérifiant l’intégrité des partitions.

ro.boot.vbmeta.device_state est locked : le vbmeta est verrouillé, donc le bootloader est en état verrouillé.

La tentative d’exécuter su échoue (inaccessible or not found), confirmant l’absence de root.
L’ensemble indique un appareil sécurisé, avec bootloader verrouillé et protections actives, sans accès root.
