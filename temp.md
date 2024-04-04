
--schema sql server column masking

https://learn.microsoft.com/zh-tw/sql/relational-databases/security/dynamic-data-masking?view=sql-server-ver16


## create test table


```sql
CREATE TABLE dbo.Membership (
    MemberID INT IDENTITY(1, 1) NOT NULL PRIMARY KEY CLUSTERED,
    FirstName VARCHAR(100) NULL,
    LastName VARCHAR(100) NOT NULL,
    Phone VARCHAR(12)  NULL,
    Email VARCHAR(100)  NOT NULL,
    DiscountCode SMALLINT  NULL
);


INSERT INTO dbo.Membership (FirstName, LastName, Phone, Email, DiscountCode)
VALUES
('Roberto', 'Tamburello', '555.123.4567', 'RTamburello@contoso.com', 10),
('Janice', 'Galvin', '555.123.4568', 'JGalvin@contoso.com.co', 5),
('Shakti', 'Menon', '555.123.4570', 'SMenon@contoso.net', 50),
('Zheng', 'Mu', '555.123.4569', 'ZMu@contoso.net', 40);
GO
```

##  create column mask on exists table

```
ALTER TABLE dbo.Membership ALTER COLUMN FirstName ADD MASKED WITH (FUNCTION = 'partial(1, "xxxxx", 1)');
ALTER TABLE dbo.Membership ALTER COLUMN Email ADD MASKED WITH (FUNCTION = 'email()');
```

## grant unmask privileges

```
--sql server 2016只能這樣授權
GRANT UNMASK  to fdc;
--sql server 2022
GRANT UNMASK ON dbo.Membership to fdc;
GRANT UNMASK ON dbo.Membership(column) to fdc;

```
