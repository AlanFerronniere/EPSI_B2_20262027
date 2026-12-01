# Les triggers classiques (DML)

## Définition
Un trigger (ou déclencheur) est un mécanisme dans les bases de données relationnelles qui permet d'exécuter automatiquement une action spécifique en réponse à certains événements sur une table ou une vue. Les événements courants qui peuvent déclencher un trigger incluent les opérations d'insertion (INSERT), de mise à jour (UPDATE) et de suppression (DELETE).

## Types de triggers
Il existe plusieurs types de triggers, notamment :
- **Before Trigger** : S'exécute avant l'opération (INSERT, UPDATE, DELETE) sur la table.
- **After Trigger** : S'exécute après l'opération sur la table.
- **Instead of Trigger** : Utilisé principalement avec les vues, il s'exécute à la place de l'opération.

## Utilisations courantes
Les triggers peuvent être utilisé pour une grande variété d'usage. L'idée principale est d'automatiser des tâches ou de maintenir l'intégrité des données. Voici quelques exemples courants :
- **Validation des données** : Assurer que les données insérées ou mises à jour respectent certaines règles.
- **Audit** : Enregistrer les modifications apportées aux données pour des raisons de sécurité ou de conformité.
- **Maintien de l'intégrité référentielle** : Assurer que les relations entre les tables restent cohérentes.
- **Calculs automatiques** : Mettre à jour automatiquement des champs dérivés ou calculés.
- **Notifications** : Envoyer des alertes ou des notifications lorsqu'une certaine condition est remplie.
- **Synchronisation des données** : Mettre à jour des tables liées ou des systèmes externes en réponse à des modifications de données.
- ...

## Exemple de création d'un trigger
Voici un exemple simple de création d'un trigger dans SQL Server qui enregistre chaque insertion dans une table `Employees` dans une table d'audit `EmployeeAudit` :

```sql
CREATE TRIGGER trg_AfterInsert_Employees
ON Employees
AFTER INSERT
AS
BEGIN
		INSERT INTO EmployeeAudit (EmployeeID, Action, ActionDate)
		SELECT i.EmployeeID, 'INSERT', GETDATE()
		FROM inserted i
END
```
Dans cet exemple, chaque fois qu'un nouvel employé est ajouté à la table `Employees`, une entrée correspondante est créée dans la table `EmployeeAudit` pour enregistrer l'action.

# Les triggers DDL (pour les administrateurs de bases de données)

Les triggers DDL (Data Definition Language) sont des déclencheurs qui réagissent aux événements de définition de données, tels que la création, la modification ou la suppression d'objets de base de données (tables, vues, procédures stockées, etc.). Ils sont principalement utilisés par les administrateurs de bases de données pour surveiller et contrôler les changements dans la structure de la base de données.

## Exemple de création d'un trigger DDL
Voici un exemple de création d'un trigger DDL dans SQL Server qui enregistre chaque création de table dans une table d'audit `DDLAudit` :

```sql
CREATE TRIGGER trg_AfterCreateTable
ON DATABASE
FOR CREATE_TABLE
AS
BEGIN
		INSERT INTO DDLAudit (EventType, ObjectName, EventDate)
		SELECT 'CREATE_TABLE', EVENTDATA().value('(/EVENT_INSTANCE/ObjectName)[1]', 'NVARCHAR(256)'), GETDATE()
END
```

Dans cet exemple, chaque fois qu'une nouvelle table est créée dans la base de données, une entrée correspondante est créée dans la table `DDLAudit` pour enregistrer l'événement.

