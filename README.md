# LAB-16-Inspection-HTTPS-Android-D-sactivation-du-SSL-Pinning-avec-Objection-Proxy-Burp-mitmproxy-
markdown_content = """# LAB-16 : Interception de Trafic HTTPS sur Android avec Objection et Burp Suite

> **Avertissement de sécurité :** Ce lab est réalisé dans un environnement de test contrôlé à des fins strictement pédagogiques. L'application cible est InsecureBankv2, une application bancaire vulnérable par conception.

## 📝 Contexte et Objectifs

L'objectif principal de ce laboratoire est de maîtriser l'interception et l'analyse des communications réseau chiffrées (HTTPS) d'une application Android. 

En temps normal, une application mobile correctement sécurisée met en œuvre un mécanisme appelé **SSL Pinning** (ancrage de certificat). Cette protection ordonne à l'application de rejeter toute communication si elle détecte qu'un proxy d'interception (comme Burp Suite) tente de se positionner au milieu de la liaison chiffrée. 

Dans ce lab, nous allons méthodiquement :
1. Router le trafic de l'émulateur vers notre proxy.
2. Forcer le système Android à faire confiance au certificat de notre autorité de certification (CA).
3. Utiliser **Objection** pour injecter des hooks en mémoire afin de désactiver dynamiquement le SSL Pinning.
4. Analyser les requêtes en clair au sein de l'historique HTTP de Burp Suite.

---

## 🛠️ Environnement de Travail

| Élément | Spécification / Détail |
| :--- | :--- |
| **Système Hôte** | Windows (PowerShell) |
| **Émulateur** | Android 11 (API 30) — Port 5554 |
| **Application Cible** | InsecureBankv2 (`com.android.insecurebankv2`) |
| **Proxy Intercepteur**| Burp Suite Community Edition (Écoute sur le port 8080) |
| **Adresse IP Hôte** | `192.168.11.130` |
| **Outils Requis** | ADB, Frida, frida-server, Objection, Burp Suite |

---

## 🚀 Guide Opérationnel Étape par Étape

### Étape 1 — Configuration du Proxy sur l'Émulateur Android
Pour intercepter les flux, nous devons contraindre l'émulateur à rediriger l'intégralité de son trafic réseau vers notre instance de Burp Suite.

1. Sur l'émulateur Android, rendez-vous dans : **Settings** → **Network & Internet** → **Wi-Fi**.
2. Modifiez la configuration du point d'accès actif (`AndroidWifi`) :
   * **Proxy :** `Manual`
   * **Proxy Hostname :** `192.168.11.130` *(L'adresse IP de votre machine Windows)*
   * **Proxy Port :** `8080`
   * **IP Settings :** `DHCP`

---

### Étape 2 — Configuration de l'Écouteur dans Burp Suite
Burp Suite doit être configuré pour accepter les connexions en provenance d'équipements tiers situés sur le réseau local virtuel.

1. Dans Burp Suite, accédez à l'onglet **Proxy** → **Proxy settings** → **Proxy listeners**.
2. Configurez ou ajoutez un écouteur avec les paramètres suivants :
   * **Bind to port :** `8080`
   * **Bind to address :** `All interfaces`
   *📌 **Note stratégique :** L'option *All interfaces* est indispensable. Elle permet à Burp d'écouter sur toutes les cartes réseau de la machine hôte, rendant le service accessible à l'adresse IP `192.168.11.130` depuis l'émulateur.*

---

### Étape 3 — Téléchargement du Certificat CA de Burp
Bien que le trafic soit redirigé, Android va bloquer les connexions HTTPS car il ne connaît pas l'éditeur du certificat de sécurité généré à la volée par Burp. Nous devons récupérer ce certificat racine.

1. Ouvrez le navigateur par défaut de l'émulateur Android.
2. Naviguez vers l'URL suivante : `http://burp`
   * *Si la page d'accueil de Burp Suite s'affiche, cela valide la bonne connectivité de l'étape 1 et 2.*
3. Cliquez sur le bouton **CA Certificate** pour lancer le téléchargement du fichier `cacert.der`.

---

### Étape 4 — Installation et Approbation du Certificat sur Android
Nous devons désormais élever le niveau de confiance accordé à ce fichier au sein du magasin de certificats d'Android.

1. Ouvrez l'application **Settings** de l'émulateur.
2. Suivez le chemin suivant :
   **Settings** → **Security** → **Encryption & credentials** → **Install a certificate** → **CA certificate**
3. Validez l'avertissement de sécurité du système.
4. Une fois l'opération terminée, le système affiche la confirmation : 
   `CA certificate installed`

---

### Étape 5 — Initialisation de l'Application via Objection
Le certificat installé permet de débloquer le HTTPS classique, mais l'application intègre ses propres contrôles stricts (SSL Pinning). Nous lançons Objection pour injecter notre agent au démarrage du processus.
