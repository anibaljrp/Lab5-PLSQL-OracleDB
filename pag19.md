-- Tabla de estudiantes
CREATE TABLE students (
    id           NUMBER(5) PRIMARY KEY,
    first_name   VARCHAR2(50) NOT NULL,
    last_name    VARCHAR2(50) NOT NULL,
    major        VARCHAR2(50) NOT NULL
);

-- Tabla de estudiantes registrados en cursos
CREATE TABLE registered_students (
    registration_id NUMBER(5) PRIMARY KEY,
    students_id     NUMBER(5) NOT NULL,
    department      VARCHAR2(10) NOT NULL,
    course          NUMBER(5) NOT NULL,
    registration_date DATE DEFAULT SYSDATE,
    CONSTRAINT fk_student FOREIGN KEY (students_id) REFERENCES students(id)
);

-- Tabla temporal para almacenar información procesada
CREATE TABLE temp_table (
    id        NUMBER(5) PRIMARY KEY,
    num_col   NUMBER(5),
    char_col  VARCHAR2(100),
    create_date DATE DEFAULT SYSDATE
);

-- Crear secuencia para registration_id
CREATE SEQUENCE seq_registered_students
    START WITH 1
    INCREMENT BY 1
    NOCACHE
    NOCYCLE;

CREATE SEQUENCE seq_temp_table
    START WITH 1
    INCREMENT BY 1
    NOCACHE
    NOCYCLE;    

-- Crear indices
CREATE INDEX idx_students_major ON students(major);
CREATE INDEX idx_registered_dept ON registered_students(department);

COMMIT;



-- Insertar estudiantes
INSERT INTO students VALUES (1, 'Joseph', 'Abrego', 'History');
INSERT INTO students VALUES (2, 'Maria', 'Martinez', 'History');
INSERT INTO students VALUES (3, 'Carlos', 'Lopez', 'Computer Science');
INSERT INTO students VALUES (4, 'Ana', 'Garcia', 'Mathematics');
INSERT INTO students VALUES (5, 'Luis', 'Rodriguez', 'History');

COMMIT;

-- Verificar los datos insertados
SET LINESIZE 200
SET PAGESIZE 50
SET WRAP OFF

COLUMN id FORMAT 999999
COLUMN first_name FORMAT A20
COLUMN last_name FORMAT A20
COLUMN major FORMAT A25

SELECT * FROM students ORDER BY id;



/* Declaración de variables para almacenar información acerca de los estudiantes que cursan la especialidad historia */
DECLARE
    v_StudentID     students.id%TYPE;
    v_FirstName     students.first_name%TYPE;
    v_LastName      students.last_name%TYPE;

    -- Cursor para recuperar la información sobre los estudiantes de Historia
    CURSOR c_HistoryStudents IS
        SELECT id, first_name, last_name
        FROM students
        WHERE major = 'History';
        
BEGIN
    DBMS_OUTPUT.PUT_LINE('=== PROCESANDO ESTUDIANTES DE HISTORIA ===');
    DBMS_OUTPUT.PUT_LINE('');
    
    -- Abre el cursor e inicializa el conjunto activo
    OPEN c_HistoryStudents;
    
    LOOP
        -- Recupera la información del siguiente estudiante
        FETCH c_HistoryStudents INTO v_StudentID, v_FirstName, v_LastName;
        
        -- Salida del bucle cuando no hay más filas que recuperar
        EXIT WHEN c_HistoryStudents%NOTFOUND;
        
        /* Procesa las filas recuperadas. En este caso matricula a cada estudiante en Historia 301, insertándolo en la tabla registered_students. Registra también el nombre y el apellido en la tabla temp_table */
        INSERT INTO registered_students (registration_id, students_id, department, course)
            VALUES (seq_registered_students.NEXTVAL, v_StudentID, 'HIS', 301);
        
        INSERT INTO temp_table (id, num_col, char_col)
            VALUES (seq_temp_table.NEXTVAL, v_StudentID, v_FirstName || ' ' || v_LastName);
        
        DBMS_OUTPUT.PUT_LINE('Procesado: ' || v_FirstName || ' ' || v_LastName || ' (ID: ' || v_StudentID || ')');
            
    END LOOP;
    
    -- Libera los recursos utilizados por el cursor
    CLOSE c_HistoryStudents;
    
    -- Confirmamos el trabajo
    COMMIT;
    
    DBMS_OUTPUT.PUT_LINE('');
    DBMS_OUTPUT.PUT_LINE('Proceso completado exitosamente.');
    DBMS_OUTPUT.PUT_LINE('Estudiantes de Historia registrados en el curso HIS 301.');

-- Manejo de excepciones
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
        ROLLBACK;
END;
/

-- Verificar los datos en registered_students
SELECT * FROM registered_students ORDER BY registration_id;
SELECT * FROM temp_table ORDER BY id;