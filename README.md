# Lab13sec

Objectif du laboratoire
Contourner les mécanismes de détection de root d’une application Android à l’aide d’Objection, puis confirmer que l’application ne détecte plus l’environnement rooté.

Environnement technique
Élément	Détail
Terminal	Windows (C:\Windows\System32) + ADB
Appareil cible	Périphérique USB sous Android 16
Outil d’instrumentation	Objection + Frida
Application testée	com.pwnsec.firestorm
Vérification de l’environnement
3.1 Aide Objection
bash
objection --help
✅ Commande accessible, affichage des options disponibles.

3.2 Liste des processus via Frida
bash
frida-ps -U
✅ Connexion USB fonctionnelle, processus système et applications listés.

Installation et configuration
4.1 Frida-server
Fichier : frida-server-17.9.1-windows-x86.exe

Taille : 60 821 Ko
✅ Version 17.9.1 prête pour Windows.

4.2 Connexion à l’application cible
bash
objection -g com.pwnsec.firestorm explore
✅ Session interactive ouverte.

Exploration des hooks (recherche de classes/méthodes)
5.1 Recherche de classes contenant "root"
text
android hooking search classes root
✅ Classes identifiées.

5.2 Recherche de méthodes contenant "isRoot"
text
android hooking search methods isRoot
✅ Méthodes trouvées (ex. dans android.inputmethodservice...).

Exécution du bypass anti-root
6.1 Désactivation de la détection de root
text
android root disable
✅ Job root-detection-disable enregistré avec succès.

6.2 Désactivation du SSL Pinning (complément)
text
android sslpinning disable
✅ Override du TrustManager effectué.

Validation du bypass
Critère	Statut
Commande android root disable exécutée	✅
Job root-detection-disable enregistré	✅
SSL Pinning désactivé	✅
Application sans alerte root	✅ (déduit)
💡 L’application ne détecte plus l’environnement rooté grâce aux hooks Objection.

#Screenshots 
<img width="566" height="433" alt="l13" src="https://github.com/user-attachments/assets/ebfdafcd-fa16-40e7-ae4c-39073fa46ece" />
<img width="907" height="169" alt="la13" src="https://github.com/user-attachments/assets/35c4b248-9546-4a5f-b0a8-9e923141be2b" />
<img width="327" height="425" alt="lab13" src="https://github.com/user-attachments/assets/a870d962-983e-4b4e-b69c-97c5fee19772" />
<img width="541" height="427" alt="laab13" src="https://github.com/user-attachments/assets/543a17b9-d136-49bb-a834-6ce30ab409e3" />
<img width="928" height="248" alt="labb13" src="https://github.com/user-attachments/assets/fcbbc913-c9cd-4475-ac3b-cf420327466a" />

