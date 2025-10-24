-- ============================================
--  DATABASE CREATION
-- ============================================

    CREATE DATABASE BankDB;

USE BankDB;

-- ============================================
-- 1️ Department Table
-- ============================================
CREATE TABLE Department (
    DeptId CHAR(6) PRIMARY KEY,
    DeptName VARCHAR(50) NOT NULL UNIQUE
);

-- ============================================
-- 2️ Employee Table
-- ============================================
CREATE TABLE Employee (
    EmpId VARCHAR(20) PRIMARY KEY CHECK (LEFT(EmpId, 2) = '26'),
    EmployeeName VARCHAR(50) NOT NULL,
    Password VARCHAR(50) NOT NULL,
    DeptId CHAR(6) NOT NULL,
    Pan VARCHAR(10) NOT NULL CHECK (Pan NOT LIKE '%[^a-zA-Z0-9]%'),
    CONSTRAINT FK_Employee_Department FOREIGN KEY (DeptId) REFERENCES Department(DeptId)
);

-- ============================================
-- 3️ Customer Table
-- ============================================
CREATE TABLE Customer (
    CustId CHAR(8) PRIMARY KEY,
    CustName VARCHAR(50) NOT NULL,
    DOB DATE NOT NULL CHECK (DATEDIFF(YEAR, DOB, GETDATE()) >= 18),
    Pan VARCHAR(10) NOT NULL CHECK (Pan NOT LIKE '%[^a-zA-Z0-9]%'),
    Address VARCHAR(100),
    PhoneNumber VARCHAR(15),
    Password VARCHAR(50) NOT NULL,
    UNIQUE (Pan)
);

-- ============================================
-- 4️ Account Table (Base Table)
-- ============================================
CREATE TABLE Account (
    AccountID CHAR(7) PRIMARY KEY,
    AccountType VARCHAR(15) CHECK (AccountType IN ('SAVING','FIXED-DEPOSIT','LOAN')),
    CustomerID CHAR(8) NOT NULL,
    OpenedBy VARCHAR(20) NOT NULL,
    OpenedByRole VARCHAR(10) CHECK (OpenedByRole IN ('EMPLOYEE','MANAGER')),
    OpenDate DATE NOT NULL DEFAULT GETDATE(),
    Status VARCHAR(10) CHECK (Status IN ('OPEN','CLOSED')) DEFAULT 'OPEN',
    ClosedDate DATE NULL,
    CONSTRAINT FK_Account_Customer FOREIGN KEY (CustomerID) REFERENCES Customer(CustId),
    CONSTRAINT FK_Account_Employee FOREIGN KEY (OpenedBy) REFERENCES Employee(EmpId)
);

-- ============================================
-- 5️ Savings Account Table
-- ============================================
CREATE TABLE SavingsAccount (
    SBAccountID CHAR(7) PRIMARY KEY,
    CustomerID CHAR(8) UNIQUE NOT NULL,
    Balance MONEY CHECK (Balance >= 1000),
    CONSTRAINT FK_SavingsAccount_Account FOREIGN KEY (SBAccountID) REFERENCES Account(AccountID),
    CONSTRAINT FK_SavingsAccount_Customer FOREIGN KEY (CustomerID) REFERENCES Customer(CustId)
);

-- ============================================
-- 6️  Savings Transaction Table
-- ============================================
CREATE TABLE SavingsTransaction (
    TransactionId INT IDENTITY(1,1) PRIMARY KEY,
    SBAccountID CHAR(7) NOT NULL,
    TransactionDate DATETIME DEFAULT GETDATE(),
    TransactionType VARCHAR(10) CHECK (TransactionType IN ('DEPOSIT','WITHDRAW')),
    Amount MONEY CHECK (Amount >= 100),
    CONSTRAINT FK_SavingsTransaction_Account FOREIGN KEY (SBAccountID) REFERENCES SavingsAccount(SBAccountID)
);

-- ============================================
-- 7️  Loan Account Table
-- ============================================
CREATE TABLE LoanAccount (
    LoanAccountID CHAR(7) PRIMARY KEY,
    CustomerID CHAR(8) NOT NULL,
    LoanAmount MONEY CHECK (LoanAmount >= 10000),
    StartDate DATE NOT NULL DEFAULT GETDATE() CHECK (StartDate <= GETDATE()),
    Tenure INT NOT NULL,
    LoanROI DECIMAL(4,2) NOT NULL,
    EMI DECIMAL(12,2) CHECK (EMI > 0),
    CONSTRAINT FK_LoanAccount_Account FOREIGN KEY (LoanAccountID) REFERENCES Account(AccountID),
    CONSTRAINT FK_LoanAccount_Customer FOREIGN KEY (CustomerID) REFERENCES Customer(CustId)
);

-- ============================================
-- 8️ Loan Transaction Table
-- ============================================
CREATE TABLE LoanTransaction (
    TransactionNo INT IDENTITY(1,1) PRIMARY KEY,
    LoanAccountID CHAR(7) NOT NULL,
    EmiDate DATE NOT NULL CHECK (EmiDate >= GETDATE()),
    Amount MONEY CHECK (Amount > 0),
    Outstanding MONEY CHECK (Outstanding >= 0),
    CONSTRAINT FK_LoanTransaction_Account FOREIGN KEY (LoanAccountID) REFERENCES LoanAccount(LoanAccountID)
);

-- ============================================
-- 9️ Fixed Deposit Account Table
-- ============================================
CREATE TABLE FixedDepositAccount (
    FDAccountID CHAR(7) PRIMARY KEY,
    CustomerID CHAR(8) NOT NULL,
    StartDate DATE NOT NULL,
    EndDate DATE NOT NULL,
    FD_ROI DECIMAL(4,2) NOT NULL,
    Amount DECIMAL(12,2) CHECK (Amount >= 10000),
    MaturityAmount AS (Amount + (Amount * FD_ROI * DATEDIFF(DAY, StartDate, EndDate) / 36500.0)),
    CONSTRAINT FK_FDAccount_Account FOREIGN KEY (FDAccountID) REFERENCES Account(AccountID),
    CONSTRAINT FK_FDAccount_Customer FOREIGN KEY (CustomerID) REFERENCES Customer(CustId)
);

-- ============================================
-- 🔟 Fixed Deposit Transaction Table
-- ============================================
CREATE TABLE FDTransaction (
    TransactionID INT IDENTITY(1,1) PRIMARY KEY,
    FDAccountID CHAR(7) NOT NULL,
    TransactionType VARCHAR(15) CHECK (TransactionType = 'FORECLOSE'),
    Amount MONEY NOT NULL CHECK (Amount > 0),
    TransactionDate DATETIME DEFAULT GETDATE(),
    CONSTRAINT FK_FDTransaction_Account FOREIGN KEY (FDAccountID) REFERENCES FixedDepositAccount(FDAccountID)
);

-- ============================================
-- 1 Manager Table
-- ============================================
CREATE TABLE Manager (
    ManagerID VARCHAR(8) PRIMARY KEY,
    ManagerName VARCHAR(50) NOT NULL,
    PAN CHAR(10) NOT NULL UNIQUE
);

-- ============================================
--  User Login Table
-- ============================================
CREATE TABLE UserLogin (
    UserID VARCHAR(20) PRIMARY KEY,
    UserName VARCHAR(50) NOT NULL UNIQUE,
    PasswordHash VARCHAR(255) NOT NULL,
    Role VARCHAR(15) CHECK (Role IN ('CUSTOMER','EMPLOYEE','MANAGER')),
    ReferenceID VARCHAR(8) NOT NULL
);

-- ============================================
--  SAMPLE DATA
-- ============================================
INSERT INTO Department VALUES ('DEPT01','DEPOSIT-MGMT'), ('DEPT02','LOAN-MGMT');

Select * from Employee

INSERT INTO UserLogin (UserID, UserName, PasswordHash, Role, ReferenceID)
VALUES
('U001', 'john', '1234', 'CUSTOMER', 'MLA001'),
('U002', 'alice', 'abcd', 'EMPLOYEE', 'E001'),
('U003', 'bob', 'xyz', 'MANAGER', 'M001');

SELECT * FROM Department;
INSERT INTO Department (Deptid, Deptname)
VALUES ('DEPT01', 'DEPOSIT-MGMT'), ('DEPT02', 'LOAN-MGMT');

Select * from Employee
Select * from UserLogin
select * from Customer
Select * from Manager

INSERT INTO Manager( ManagerID,ManagerName, PAN)
VALUES('M001','bob','FGH234K');




UPDATE UserLogin
SET UserName = ReferenceID
WHERE Role = 'CUSTOMER' AND ISNULL(ReferenceID, '') <> '';

-- Add all managers to Employee table



-- show all login rows with lengths and quoted values to reveal spaces
SELECT UserID, UserName, PasswordHash, Role, ReferenceID,
       LEN(ISNULL(UserName,'')) AS UserNameLen, LEN(ISNULL(PasswordHash,'')) AS PasswordLen,
       QUOTENAME(UserName) AS UserNameQuoted, QUOTENAME(ReferenceID) AS ReferenceQuoted
FROM UserLogin;

-- show customers and employees for reference presence
SELECT CustId, CustName, Pan, Password, QUOTENAME(CustId) AS CustIdQuoted FROM Customer;
SELECT EmpId, EmployeeName, Pan, Password, QUOTENAME(EmpId) AS EmpIdQuoted FROM Employee;

select * from FixedDepositAccount
select * from Account
select * from UserLogin

Select * from FDTransaction

Select * from LoanTransaction

Select * from LoanAccount

Select * from SavingsTransaction


