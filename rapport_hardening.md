# Rapport de Durcissement du Système (Hardening)

**Nom :** Kembe Mutamba Vincent

**Cours :** Administration Système

**Machine :** Ubuntu 22.04 (Vagrant)

---

# 1. Hardening Index initial

**Capture d'écran du Hardening Index avant les modifications :**

> Insérer ici la capture d'écran obtenue lors du premier audit Lynis.

---

# 2. Actions entreprises pour résoudre trois suggestions de sécurité de Lynis

## Suggestion 1 : Désactiver la connexion SSH de l'utilisateur root

### Description

Pour empêcher les connexions directes du compte root via SSH, la configuration du serveur SSH a été modifiée.

### Commandes exécutées

```bash
sudo nano /etc/ssh/sshd_config
```

Modification :

```
PermitRootLogin no
```

Vérification :

```bash
sudo sshd -t
```

Redémarrage du service :

```bash
sudo systemctl restart ssh
```

---

## Suggestion 2 : Désactiver l'authentification par mot de passe

### Description

Afin d'améliorer la sécurité des connexions SSH, l'authentification par mot de passe a été désactivée.

### Commandes exécutées

```bash
sudo nano /etc/ssh/sshd_config
```

Modification :

```
PasswordAuthentication no
```

Vérification :

```bash
sudo sshd -t
```

Puis :

```bash
sudo systemctl restart ssh
```

---

## Suggestion 3 : Mise à jour des paquets

### Description

Les paquets du système ont été mis à jour afin de corriger les vulnérabilités connues.

### Commandes exécutées

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

Redémarrage :

```bash
sudo reboot
```

---

# 3. Différence entre SIGTERM (15) et SIGKILL (9)

SIGTERM (15) est un signal demandant à un processus de s'arrêter proprement. Le programme peut enregistrer son travail et libérer les ressources avant de quitter.

SIGKILL (9) force immédiatement l'arrêt du processus. Il ne peut pas être intercepté ni ignoré par le programme. Il est utilisé lorsque le processus ne répond plus.

---

# 4. But de la limitation ajoutée dans limits.conf

Le fichier limits.conf permet de limiter les ressources qu'un utilisateur peut consommer, comme le nombre maximal de processus ou de fichiers ouverts. Cette limitation évite qu'un utilisateur monopolise les ressources du système et améliore la stabilité ainsi que la sécurité du serveur.

---

# Conclusion

Les différentes actions de durcissement réalisées ont permis d'améliorer la sécurité de la machine virtuelle. La configuration SSH a été renforcée, les paquets ont été mis à jour et des limitations de ressources ont été appliquées conformément aux recommandations de Lynis.
