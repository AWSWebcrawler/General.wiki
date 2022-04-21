# Identity and Access Management (IAM)
- AWS Identity and Access Management (IAM) ist ein Webservice, der dabei hilft, den Zugriff auf AWS-Ressourcen zu steuern.
- IAM wird verwendet, um zu steuern, wer authentifiziert (angemeldet) und autorisiert (Berechtigungen besitzt) ist, Ressourcen zu nutzen.
- Bei Neuerstellung eines AWS-Kontos enthält es zunächst nur eine einzelne Anmeldeidentität (Stammbenutzer), die über Vollzugriff auf sämtliche AWS-Services und -Ressourcen im Konto verfügt. Dieser soll jedoch nur selten verwendet werden.
![image](https://user-images.githubusercontent.com/82718586/164262968-6ea18e70-7c04-414a-b21a-9428510a7ffa.png)


## IAM-Benutzer
- Ein IAM-Benutzer besteht aus einem Namen und einer Anmeldeinformation
- Kann Anwendung oder Person darstellen
- Bei Anlage ohne Berechtigungen
- Dem Benutzer können individuell Berechtigungen zugeordnet werden
- Bei der Useranlage erstellt IAM einen Anzeigenamen
- Amazon Ressourcenname (ARN) => identifiziert User eindeutig im gesamten AWS System 
- Eindeutige ID => wird nur zurückgegeben (z.B. bei APIs oder Windows Powershell)

## IAM-Group
- Eine IAM-Gruppe ist eine Auswahl von IAM-Benutzern
- Gruppen ermöglichen es Berechtigungen für mehrere Benutzer zu vergeben => leichtere Verwaltung (z.B. Gruppe Admins)
- Eine Gruppe kann viele Benutzer enthalten und ein Benutzer kann mehreren Gruppen angehören
- Gruppen können nicht verschachtelt werden. Sie können nur Benutzer, nicht andere Gruppen enthalten

## IAM-Policy
- Der Zugriff in AWS wird verwaltet, indem Richtlinien (Policies) erstellt werden und diese an IAM-Identitäten (Benutzer, Benutzergruppen oder Rollen) 
  oder AWS-Ressourcen anfügt werden.
- Eine Richtlinie ist ein Objekt in AWS, das, wenn es einer Identität oder Ressource zugeordnet wird, deren Berechtigungen definiert, einzelne Funktionen 
  und Ressourcen zu nutzen.
![image](https://user-images.githubusercontent.com/82718586/164256140-7c90ec67-66f4-4329-a59b-e3c597845661.png)
- Sid: Name der Richtlinie
- Effect: Zugriff erlauben (Allow) oder verweigern (Deny)
- Action: Definiert, welche Funktion erlaubt wird.

## IAM-Role
- Eine IAM-Rolle ist eine IAM-Identität, die mit bestimmten Berechtigungen erstellt werden kann. 
- Eine IAM-Rolle ist einem IAM-Benutzer ähnlich, weil es sich um eine AWS-Identität mit Berechtigungsrichtlinien handelt, die festlegen, welche Aktionen 
  die Identität in AWS ausführen kann und welche nicht. 
- Eine Rolle ist jedoch nicht einer einzigen Person zugeordnet, sondern kann von allen Personen angenommen werden, die diese Rolle benötigen.




