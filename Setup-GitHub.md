Dans la documentation qui suit on fait référence aux variables définies dans [Setup Environment](Setup-Environment)

## Clef SSH
En utilisant un terminal PowerShell ADMIN
```ps
ssh-keygen -t ed25519 -C "your_email@example.com"
# Sauvegarde dans C:\Users\xxxxx/.ssh/id_ed25519 (crée 2 fichiers)
Get-Service -Name ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
ssh-add C:\Users\xxxxx\.ssh\id_ed25519
```

Ajouter la clef publique dans l'interface GitHub.

Tester la connexion
```bash
ssh -T git@github.com
```

## Cloner le projet
Il faut bien évidemment avoir préalablement installé [Git Windows](https://git-scm.com/install/windows).

```bat
cd /D %_GIT_ROOT%
git clone git@github.com:Oceanis-Apollo/apollo-simulation.git
cd apollo-simulation
git config user.name "My Name"
git config user.email myadrees@somewhere
git config core.autocrlf true
```
