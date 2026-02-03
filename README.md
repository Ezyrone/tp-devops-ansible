# tp-devops-ansible

Ce depot contient le TP Ansible (execution locale) base sur le document `TP_Ansible_Ubuntu_chemins.docx`.

## Ce qui a ete fait

- Creation du projet Ansible en local dans `tp-ansible-local`.
- Creation de l'inventaire local.
- Ajout du playbook pour installer et demarrer Apache2.
- Ajout d'une page HTML personnalisee pour valider le deploiement.

## Structure du projet

- `tp-ansible-local/inventory`
- `tp-ansible-local/playbook.yml`
- `tp-ansible-local/files/index.html`

## Contenu cle

- Inventaire local:

```ini
[local]
localhost ansible_connection=local
```

- Playbook (resume des actions):

1. Installer `apache2`.
2. Demarrer et activer le service `apache2`.
3. Deployer la page d'accueil vers `/var/www/html/index.html`.

- Page HTML:

```html
<html>
  <body>
    <h1>Bonjour Damien ! Votre serveur Apache est configure par Ansible.</h1>
  </body>
</html>
```

## Execution

Depuis `tp-ansible-local`:

```sh
ansible-playbook -i inventory playbook.yml
```

Verification:

```sh
curl http://localhost
```

## Nettoyage (optionnel)

```sh
sudo apt remove -y apache2
sudo apt autoremove -y
rm -rf ~/tp-ansible-local
```
