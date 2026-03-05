Két külön Git user használata egy gépen – Gyakorlati útmutató
Ez a dokumentum bemutatja, hogyan tudsz két külön felhasználót használni Git-ben ugyanazon a gépen. Találsz benne repo-szintű beállításokat, SSH kulcsok és SSH config használatát, ideiglenes környezeti változókat, valamint tippeket GitHub fiók váltásához.
1) Repo-szintű user beállítás (legegyszerűbb)
Minden repository saját usernévvel és e-mail címmel dolgozhat, függetlenül a globális beállításoktól.

cd /path/to/repoA
# Repo A user-e
git config user.name "User1"
git config user.email "user1@example.com"

cd /path/to/repoB
# Repo B user-e
git config user.name "User2"
git config user.email "user2@example.com"

2) Két külön SSH kulcs + SSH config (több GitHub fiókhoz)
Külön SSH kulcsokkal és SSH configgal elválaszthatod a fiókokat. A .pub kulcsokat a megfelelő GitHub fiókokhoz add hozzá.

# 2.1 Két külön kulcs létrehozása
ssh-keygen -t ed25519 -f ~/.ssh/id_user1 -C "user1@example.com"
ssh-keygen -t ed25519 -f ~/.ssh/id_user2 -C "user2@example.com"

# 2.2 SSH config (~/.ssh/config)
# Ha nincs, hozd létre a fájlt.
# Tartalma:
# --- User1 GitHub account ---
Host github-user1
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_user1

# --- User2 GitHub account ---
Host github-user2
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_user2

# 2.3 Klónozás / remote beállítás külön host-aliasokkal
# User1-ként:
git clone git@github-user1:user1/repo.git
# User2-ként:
git clone git@github-user2:user2/repo.git

# Már meglévő repo-hoz remote átállítása például User2-re:
cd /path/to/repo
git remote set-url origin git@github-user2:user2/repo.git

3) Ideiglenes user váltás környezeti változókkal (egy terminálra)
Amíg a terminál nyitva van, a beállított user lesz az author/committer.

# User1 ideiglenesen
export GIT_AUTHOR_NAME="User1"
export GIT_AUTHOR_EMAIL="user1@example.com"
export GIT_COMMITTER_NAME="User1"
export GIT_COMMITTER_EMAIL="user1@example.com"

# User2 ideiglenesen
export GIT_AUTHOR_NAME="User2"
export GIT_AUTHOR_EMAIL="user2@example.com"
export GIT_COMMITTER_NAME="User2"
export GIT_COMMITTER_EMAIL="user2@example.com"

4) GitHub fiók váltás – gyakorlati stratégiák
A) SSH host alias alapú váltás (ajánlott, tartós):

# A remote URL-ben az alias határozza meg, melyik fiók használódik.
# Átváltás másik fiókra ugyanazon repo-ban:
cd /path/to/repo
# User1 -> User2
git remote set-url origin git@github-user2:user2/repo.git
# Vissza User1-re
git remote set-url origin git@github-user1:user1/repo.git
cd /path/to/repo
# Példa GitHub noreply e-mailre:
# 123456+felhasznalonev@users.noreply.github.com
C) GitHub CLI (gh) használata – opcionális:

# Ha használod a GitHub CLI-t, több fiókot is tárolhatsz, és repo-nként válthatsz.
# Bejelentkezés:
gh auth login
# Aktív auth megtekintése:
gh auth status
# Másik fiók hozzáadása külön hostname-nel (például github.com-hoz már van egy):
# (A gh képes több auth profilt kezelni, és a repo .git/config hostname-e alapján választ.)
# Kijelentkezés:
gh auth logout

5) Tippek és hibakeresés
•	A commitokban szereplő név/e-mail csak metaadat; GitHub a profilodhoz társítja, ha az e-mail egyezik.
•	SSH kulcs jogosultság: a privát kulcs fájl legyen 600 (chmod 600 ~/.ssh/id_user1).
•	Ha a kulcsot nem használja az ssh, add hozzá az ssh-agenthez: eval $(ssh-agent -s); ssh-add ~/.ssh/id_user1
•	Teszteld, melyik kulccsal próbál kapcsolódni: ssh -T git@github.com vagy ssh -T git@github-user1
•	Repo-nként külön user: git config user.name / user.email a legegyszerűbb.

git config user.email "123456+felhasznalonev@users.noreply.github.com"


B) Repo-szintű e-mail + GitHub profilhoz illesztés:

