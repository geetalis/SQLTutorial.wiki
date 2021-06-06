Welcome to the SQLTutorial wiki!

--1. Create a Database
CREATE DATABASE SQLTutorial

--2. Create a Table
CREATE TABLE ITStudents(
StudentID int,
FirstName varchar(50),
LastName varchar(50),
Age int,
Gender varchar(20),
Course varchar(50)
);

CREATE TABLE StudentCourse(
StudentID int,
CourseID varchar(20),
CourseName varchar(50),
TrainerName varchar(50)
)

--3. INSERT INTO SPECIFIC COLUMNS

INSERT INTO ITStudents (StudentID,FirstName, LastName, Gender, Course)
VALUES (100, 'Geetali', 'Som', Female,'Automation QA');

--4. INSERT INTO ALL COLUMNS

INSERT INTO ITStudents
VALUES (101, 'Prisha', 'C',22, 'Female','Java');

INSERT INTO ITStudents
VALUES (102, 'Mishti', 'Sen',24, 'Female','Selenium');

INSERT INTO ITStudents
VALUES (103, 'Raj', 'Gupta',28, 'Male','Java');

INSERT INTO ITStudents
VALUES (104, 'Yash', 'Roy',26, 'Male','Manual QA');

INSERT INTO ITStudents
VALUES (105, 'priti', 'D',25, 'Female','Python');

INSERT INTO ITStudents
VALUES (106, 'shah', 'R',30, 'Male','SQL');

INSERT INTO ITStudents
VALUES (107, 'Ash', 'Roy',35, 'Male','SQL');

INSERT INTO ITStudents
VALUES (108, 'Ridh', 'Kapoor',35, 'Male','Angular JS');

INSERT INTO StudentCourse
VALUES (101, 'JAV1', 'Java', 'Geetali');

INSERT INTO StudentCourse
VALUES (null, 'JAVSCRIPT1', 'JAvascript', 'Rishi');

INSERT INTO StudentCourse
VALUES (102, 'SEL1', 'Selenium', 'Geetali');

INSERT INTO StudentCourse
VALUES (103, 'JAV1', 'Java', 'Geetali');

INSERT INTO StudentCourse
VALUES (104, 'QA1', 'Java', 'Ravi');

INSERT INTO StudentCourse
VALUES (106, 'SQL1', 'SQL', 'Ravi');

INSERT INTO StudentCourse
VALUES (107, 'SQL1', 'SQL', 'Ravi');


--5. SELECT ALL RECORDS
SELECT * FROM ITStudents

--6. SELECT USING WHERE
SELECT * FROM ITStudents WHERE FirstName = 'Prisha'

--7. SELECT USING WHERE , AND
SELECT * FROM ITStudents WHERE FirstName = 'Prisha' AND LastName ='C'

--8. SELECT USING  WHERE , OR
SELECT * FROM ITStudents WHERE FirstName = 'Prisha' OR FirstName ='Priti'

--9. SELECT USING  WHERE , IN
SELECT * FROM ITStudents
WHERE Course IN ('Java', 'SQL', 'Selenium');

--10. SELECT USING  WHERE , NOT IN
SELECT * FROM ITStudents
WHERE Course NOT IN ('Java', 'SQL', 'Selenium');

--11. SELECT USING  WHERE , BETWEEN
SELECT * FROM ITStudents
WHERE Age BETWEEN 20 AND 25

--12. SELECT DISTINCT 
SELECT DISTINCT Course FROM ITStudents;

--13. SELECT ORDER BY
SELECT * FROM ITStudents
ORDER BY AGE DESC;

--14. UPDATE
UPDATE ITStudents
SET LastName= 'Schmidt', Course= 'Java'
WHERE FirstName= 'Shah';

--15. DELETE 
DELETE FROM ITStudents WHERE FirstName='Ridh';

--16. SELECT TOP
SELECT TOP 3 * FROM ITStudents;

--17. MIN , ALIAS
SELECT MIN(Age) AS youngestStudent
FROM ITStudents;

--18. SUM()
SELECT SUM(Age)
FROM ITStudents;

--19. WILDCARDS LIKE
SELECT * FROM ITStudents
WHERE FirstName LIKE 'a%';

SELECT * FROM ITStudents
WHERE FirstName LIKE 'r%j';

SELECT * FROM ITStudents
WHERE FirstName LIKE 'a__%';

SELECT * FROM ITStudents
WHERE FirstName LIKE '_h%';

SELECT * FROM ITStudents
WHERE Course LIKE '[j-s]%';

--18. ALTER TABLE DROP COLUMN
ALTER TABLE ITStudents
DROP COLUMN Age;

--19. ALTER TABLE ADD COLUMN
ALTER TABLE ITStudents
ADD COLUMN Age int;

--20. ALTER TABLE MODIFY COLUMN
ALTER TABLE ITStudents
ALTER COLUMN FirstName varchar(50);

--21. 






