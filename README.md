# Sec-Mobile-Lab6
# Rapport d’audit sécurité mobile — Analyse OWASP Uncrackable Level 1

## 1. Introduction et périmètre

Ce document présente une analyse de sécurité statique et dynamique réalisée sur l’application **OWASP Uncrackable-Level1**.  
L’objectif est d’identifier des faiblesses liées aux bonnes pratiques OWASP MASVS / MASTG, notamment dans les domaines de la cryptographie, de la résistance aux attaques et du stockage.

L’analyse a été effectuée dans un environnement contrôlé à des fins pédagogiques.

---

## 2. Référentiel et méthodologie

Les tests s’appuient sur :
- OWASP MASVS v2 (Mobile Application Security Verification Standard)
- OWASP MASTG (Mobile Application Security Testing Guide)

Méthodologie utilisée :
- Analyse statique de l’APK (JADX, extraction DEX)
- Inspection du code Java décompilé
- Vérification des mécanismes de sécurité intégrés
- Tests de validation des protections applicatives

---

## 3. Synthèse des résultats

| Domaine | Niveau de conformité | Observations |
|--------|---------------------|--------------|
| Cryptographie | Non conforme | Clé statique + algorithme faible |
| Résilience | Non conforme | Root detection contournable |
| Stockage | Non conforme | Sauvegarde Android activée |
| Logique applicative | Partiel | Vérification uniquement côté client |

---

## 4. Analyse des problèmes de sécurité
<img width="1670" height="822" alt="image" src="https://github.com/user-attachments/assets/ff01077f-2909-4a94-abfc-a6370ea95d95" />
<img width="1404" height="131" alt="image" src="https://github.com/user-attachments/assets/4c5d5994-f9bb-4385-ac6c-d4017b9130ed" />

### 4.1 Gestion cryptographique inadéquate

L’application utilise une clé dérivée de manière statique directement intégrée dans le bytecode.

La clé est construite via un hash MD5 appliqué sur une chaîne constante, ce qui la rend reproductible sans exécution de l’application.

Ce choix de conception entraîne :
- exposition directe de la clé dans le code
- absence de mécanisme de rotation
- chiffrement réversible hors contexte applicatif

---

### 4.2 Utilisation d’un mode de chiffrement faible

Le mode **AES/ECB** est utilisé pour le chiffrement des données sensibles.

Ce mode présente plusieurs limitations :
- absence d’IV (vecteur d’initialisation)
- répétition de motifs dans les données chiffrées
- vulnérabilité à l’analyse statistique

Une implémentation moderne devrait privilégier un mode authentifié tel que AES-GCM.

---

### 4.3 Mécanismes de détection d’environnement insuffisants

L’application tente de détecter un environnement compromis (root / debug) via plusieurs heuristiques simples :
- présence de binaires système suspects
- inspection de variables d’environnement
- vérification des tags de build

Ces contrôles sont statiques et facilement manipulables à l’exécution, ce qui réduit fortement leur efficacité.

---

### 4.4 Logique de validation entièrement côté client

La vérification du secret utilisateur est effectuée localement dans l’application sans interaction serveur.

Conséquences :
- la logique métier est exposée
- la validation peut être reproduite ou contournée
- aucune autorité externe ne confirme la validité de la donnée

Une architecture sécurisée devrait déléguer cette validation à un backend sécurisé.

---

### 4.5 Configuration de sauvegarde non sécurisée

Le paramètre Android `allowBackup` est activé, ce qui permet la création de sauvegardes complètes de l’application.

Cela peut entraîner :
- extraction des données via ADB
- récupération de fichiers internes sensibles
- exposition de données applicatives sans root

---
## 6. Conclusion

L’analyse de l’application Uncrackable Level 1 met en évidence plusieurs faiblesses structurelles typiques des applications de démonstration sécuritaire :

- mauvaise gestion des clés cryptographiques
- utilisation de primitives obsolètes ou inadaptées
- protections anti-tampering facilement contournables
- absence de validation serveur

Dans un contexte réel, ces failles permettraient à un attaquant de récupérer des secrets applicatifs sans effort important.
