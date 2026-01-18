 
<img width="512" height="768" alt="image" src="https://github.com/user-attachments/assets/b93e4cfb-585b-4e22-98f5-86feca5edd3b" />

# 1. Hoofdbranches
## 1.1 main

Bevat altijd de laatst vrijgegeven, stabiele code.

Elke commit op main representeert een release (versie).

Nieuwe software wordt via pull requests naar main gebracht.

## 1.2 develop

Bevat de laatste geïntegreerde functionaliteit die klaarstaat voor de volgende release.

Teamleden werken samen door feature-branches naar develop te mergen via pull requests.

## 1.3 release

Wordt gebruikt om een release voor te bereiden zonder de doorontwikkeling op develop te blokkeren.

Bevat stabiele code die klaar is voor de laatste testfase voor release.

Ondersteunt parallelle releases.

# 2. Ondersteunende branches
## 2.1 Feature branches

Naamgeving:

feature/<naam>

Doel: parallel ontwikkelen van meerdere features.

Flow:

Branch afsplitsen van develop.

Regelmatig synchroniseren met develop om merge-conflicten te beperken.

Via pull request mergen naar develop.

## 2.2 Release branches

Naamgeving:

release/<versie>

Doel: meerdere releases parallel kunnen voorbereiden.

Flow:

Branch afsplitsen van develop wanneer een release freeze begint.

Alleen bugfixes, documentatie-updates en kleine wijzigingen zijn toegestaan.

Zodra de release klaar is:

Merge naar main (maakt de release officieel).

Merge terug naar develop (om bugfixes terug te brengen).

## 2.3 Hotfix branches

Naamgeving:

hotfix/<versie>

Doel: kritieke problemen oplossen op reeds vrijgegeven software.

Flow:

Branch afsplitsen van main.

Fix uitvoeren.

Mergen:

Terug naar main (snelle release).

Terug naar develop en eventueel naar open release/* branches.

# 3. Pull Requests gebruik

Pull requests worden gebruikt voor:

Features → develop

Release bugfixes → release/<versie>

Hotfixes → main + develop

Final release → main

Elke PR bevat:

Code-review door teamleden

Automatische testen

Mogelijke kwaliteitschecks (linting, security scans)

# Voordelen
Wij hebben gemerkt tijdens het aanhouden van deze branching model dat het wel fijn werkt en je duidelijk weet wat welke branch doet. Het is handig dat feature branches alleen features hebben en dat deze alleen naar development gepushed mogen worden. 

Als er een fout in een branch zit is de hotfix branch daar een goede en makkelijke oplossing voor. Ook kan je atlijd van release of main code halen die moet namelijk zonder fouten zijn.

Je kan makkelijk van de develop branch naar de release branch pushen en andersom. Het is handig dat de code op release werkt en geen fouten in staat. Ook is een voordeel dat de main de branch is met het huidige product. 


# Nadelen
Je kan niet zo makkelijk van een feature branch gelijk naar release of main toe volgens dit model en dit is niet zo handig werken.