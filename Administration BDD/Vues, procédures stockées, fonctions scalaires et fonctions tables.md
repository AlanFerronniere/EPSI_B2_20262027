
Dans SQL Server, il existe plusieurs types d'objets de base de données qui permettent de structurer et de manipuler les données de différentes manières. Parmi ces objets, on trouve les vues, les procédures stockées, les fonctions scalaires et les fonctions tables.
# Vues

## Définition
Une vue est une table virtuelle basée sur le résultat d'une requête SQL. Elle permet de simplifier l'accès aux données en encapsulant des requêtes complexes et en présentant les données sous une forme plus conviviale.
L'utilisation des vues peut améliorer la sécurité en limitant l'accès aux colonnes spécifiques d'une table.

## Exemple de création d'une vue (sur Northwind)
```sql
CREATE VIEW vw_EmployeeDetails AS
SELECT EmployeeID, FirstName, LastName, Title
FROM Employees
WHERE Title = 'Sales Representative';
```

Cette vue affiche les détails des employés ayant le titre "Sales Representative". En utilisant cette vue, les utilisateurs peuvent facilement accéder à ces informations sans avoir à écrire la requête complète à chaque fois, et sans accéder à toutes les colonnes et lignes de la table Employees.

# Procédures stockées

## Définition
Une procédure stockée est un ensemble précompilé d'instructions SQL qui peut être exécuté sur le serveur de base de données. Les procédures stockées permettent de réutiliser du code, d'améliorer les performances et de centraliser la logique métier.
Une procédure stockée peut être utilisée pour : 
- manipuler des données en écritures (une sorte de script stocké pour pouvoir faire un traitement complexe sur les données).
- retourner des résultats (une sorte de vue paramétrée).
## Exemple de création d'une procédure stockée (sur Northwind)
```sql
CREATE PROCEDURE GetEmployeeByID
		@EmployeeID INT
		AS
		SELECT EmployeeID, FirstName, LastName, Title
		FROM Employees
		WHERE EmployeeID = @EmployeeID
```

Cette procédure stockée permet de récupérer les détails d'un employé en fonction de son ID. Les utilisateurs peuvent appeler cette procédure avec un ID spécifique pour obtenir les informations correspondantes.

## Exemple de procédure stockée pour manipuler des données (sur Northwind)
```sql
CREATE PROCEDURE UpdateEmployeeTitle
		@EmployeeID INT,
		@NewTitle NVARCHAR(50)
		AS
		UPDATE Employees
		SET Title = @NewTitle
		WHERE EmployeeID = @EmployeeID
```

Cette procédure stockée permet de mettre à jour le titre d'un employé en fonction de son ID.

## Exemple d'appel d'une procédure stockée
L'appel se fait avec la commande EXEC :
```sql
EXEC GetEmployeeByID 1;
EXEC UpdateEmployeeTitle 1, 'Senior Sales Representative';
```


# Fonctions scalaires

## Définition
Une fonction scalaire est une fonction définie par l'utilisateur qui retourne une seule valeur. Elle peut être utilisée dans des expressions SQL, des clauses WHERE, des clauses SELECT, etc.
## Exemple de création d'une fonction scalaire (sur Northwind)
```sql
CREATE FUNCTION dbo.GetFullName
(
		@FirstName NVARCHAR(50),
		@LastName NVARCHAR(50)
)
RETURNS NVARCHAR(101)
AS
BEGIN
		RETURN @FirstName + ' ' + @LastName
END
```
Cette fonction scalaire prend le prénom et le nom de famille en entrée et retourne le nom complet en concaténant les deux valeurs.

## Exemple d'utilisation d'une fonction scalaire
```sql
SELECT dbo.GetFullName(FirstName, LastName) AS FullName
FROM Employees;
```
Cette requête utilise la fonction scalaire pour afficher le nom complet de chaque employé dans la table Employees. Notez que pour les fonctions, on est obligé de préfixer le nom de la fonction par le schéma (ici dbo).

# Fonctions tables

## Définition
Une fonction table est une fonction définie par l'utilisateur qui retourne un ensemble de résultats sous forme de table. Elle peut être utilisée dans des requêtes SQL comme une table normale.
C'est une sorte de vue paramétrée.

## Fonction table incluse
Une fonction table incluse (inline table-valued function) est une fonction table qui ne contient qu'une seule instruction RETURN avec une requête SELECT. Elle est généralement plus performante que les fonctions table multi-instructions car elle est optimisée par le moteur de base de données.

### Exemple de création d'une fonction table (sur Northwind)
```sql
CREATE FUNCTION dbo.GetEmployeesByTitle
(
		@Title NVARCHAR(50)
)
RETURNS TABLE
AS
RETURN
(
		SELECT EmployeeID, FirstName, LastName, Title
		FROM Employees
		WHERE Title = @Title
)
```
Cette fonction table prend un titre en entrée et retourne une table contenant les détails des employés ayant ce titre.

### Exemple d'utilisation d'une fonction table
```sql
SELECT *
FROM dbo.GetEmployeesByTitle('Sales Representative');
```

Cette requête utilise la fonction table pour obtenir les détails des employés ayant le titre "Sales Representative".

## Fonction table multi-instructions
Une fonction table multi-instructions (multi-statement table-valued function) est une fonction table qui peut contenir plusieurs instructions SQL. Elle nécessite la déclaration d'une table de retour.
### Exemple de création d'une fonction table multi-instructions (sur Northwind)
Cette fonction table multi-instructions utilise une table variable pour stocker les résultats avant de les retourner et plusieurs instructions pour remplir cette table.
```sql
CREATE FUNCTION dbo.GetEmployeesByTitleMulti
(
		@Title NVARCHAR(50)
)
RETURNS @EmployeeTable TABLE
(
		EmployeeID INT,
		FirstName NVARCHAR(50),
		LastName NVARCHAR(50),
		Title NVARCHAR(50)
)
AS
BEGIN
		INSERT INTO @EmployeeTable (EmployeeID, FirstName, LastName, Title)
		SELECT EmployeeID, FirstName, LastName, Title
		FROM Employees
		WHERE Title = @Title

		-- Vous pouvez ajouter d'autres instructions ici si nécessaire

		RETURN
END
```

Cette fonction table multi-instructions prend un titre en entrée et retourne une table contenant les détails des employés ayant ce titre.

### Exemple d'utilisation d'une fonction table multi-instructions
```sql
SELECT *
FROM dbo.GetEmployeesByTitleMulti('Sales Representative');
```
Cette requête utilise la fonction table multi-instructions pour obtenir les détails des employés ayant le titre "Sales Representative".





