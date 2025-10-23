-- Limpieza previa (elimina tablas y secuencias si ya existen)
BEGIN
    EXECUTE IMMEDIATE 'DROP TABLE registered_students';
EXCEPTION WHEN OTHERS THEN NULL;
END;
/

BEGIN
    EXECUTE IMMEDIATE 'DROP TABLE temp_table';
EXCEPTION WHEN OTHERS THEN NULL;
END;
/

BEGIN
    EXECUTE IMMEDIATE 'DROP TABLE students';
EXCEPTION WHEN OTHERS THEN NULL;
END;
/

BEGIN
    EXECUTE IMMEDIATE 'DROP SEQUENCE seq_registered_students';
EXCEPTION WHEN OTHERS THEN NULL;
END;
/

BEGIN
    EXECUTE IMMEDIATE 'DROP SEQUENCE seq_temp_table';
EXCEPTION WHEN OTHERS THEN NULL;
END;
/

-- Creación de tablas necesarias
CREATE TABLE students (
    id NUMBER PRIMARY KEY,
    first_name VARCHAR2(30),
    last_name VARCHAR2(30),
    major VARCHAR2(50)
);

CREATE TABLE registered_students (
    registration_id NUMBER PRIMARY KEY,
    students_id NUMBER,
    department VARCHAR2(10),
    course NUMBER,
    CONSTRAINT fk_students FOREIGN KEY (students_id) REFERENCES students(id)
);

CREATE TABLE temp_table (
    id NUMBER PRIMARY KEY,
    num_col NUMBER,
    char_col VARCHAR2(100),
    create_date DATE DEFAULT SYSDATE
);

-- Creación de secuencias
CREATE SEQUENCE seq_registered_students START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_temp_table START WITH 1 INCREMENT BY 1;

-- Inserción de datos de ejemplo en students
INSERT INTO students VALUES (1, 'Ana', 'Castillo', 'History');
INSERT INTO students VALUES (2, 'Luis', 'Mendoza', 'Engineering');
INSERT INTO students VALUES (3, 'María', 'Ríos', 'History');
INSERT INTO students VALUES (4, 'Carlos', 'Torres', 'Mathematics');
INSERT INTO students VALUES (5, 'Elena', 'Gómez', 'History');
COMMIT;

-- Bloque pl/sql principal con cursor y manejo de excepciones
SET SERVEROUTPUT ON;

DECLARE
    -- Cursor para recuperar la información sobre los estudiantes de Historia
    CURSOR c_HistoryStudents IS
        SELECT id, first_name, last_name
        FROM students
        WHERE major = 'History';

BEGIN
    DBMS_OUTPUT.PUT_LINE('============================================');
    DBMS_OUTPUT.PUT_LINE('=== PROCESANDO ESTUDIANTES DE HISTORIA ===');
    DBMS_OUTPUT.PUT_LINE('============================================');
    DBMS_OUTPUT.PUT_LINE('');

    -- Inicio del bucle: open implícito del cursor
    FOR v_StudentData IN c_HistoryStudents LOOP
        BEGIN
            -- Insertar en la tabla de estudiantes registrados
            INSERT INTO registered_students (registration_id, students_id, department, course)
            VALUES (seq_registered_students.NEXTVAL, v_StudentData.id, 'HIS', 301);

            -- Insertar en tabla temporal
            INSERT INTO temp_table (id, num_col, char_col)
            VALUES (seq_temp_table.NEXTVAL, v_StudentData.id, v_StudentData.first_name || ' ' || v_StudentData.last_name);

            DBMS_OUTPUT.PUT_LINE(' Procesado: ' || v_StudentData.first_name || ' ' || v_StudentData.last_name ||
                                 ' (ID: ' || v_StudentData.id || ')');

        EXCEPTION
            WHEN DUP_VAL_ON_INDEX THEN
                DBMS_OUTPUT.PUT_LINE(' Registro duplicado para el estudiante ID: ' || v_StudentData.id);
            WHEN OTHERS THEN
                DBMS_OUTPUT.PUT_LINE(' Error procesando ID ' || v_StudentData.id || ': ' || SQLERRM);
        END;
    END LOOP;

    COMMIT;

    DBMS_OUTPUT.PUT_LINE('');
    DBMS_OUTPUT.PUT_LINE(' Proceso completado exitosamente.');
    DBMS_OUTPUT.PUT_LINE('--------------------------------------------');
    DBMS_OUTPUT.PUT_LINE('Estudiantes de Historia registrados en el curso HIS301:');
    DBMS_OUTPUT.PUT_LINE('');

    -- Mostrar los resultados de la tabla temporal
    FOR rec IN (
        SELECT num_col AS id,
               char_col AS nombre_completo,
               TO_CHAR(create_date, 'DD/MM/YYYY HH24:MI') AS fecha_registro
        FROM temp_table
        ORDER BY id
    ) LOOP
        DBMS_OUTPUT.PUT_LINE('ID: ' || rec.id || ' - ' || rec.nombre_completo || ' (' || rec.fecha_registro || ')');
    END LOOP;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE(' No se encontraron estudiantes de Historia.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE(' Error general en el bloque: ' || SQLERRM);
        ROLLBACK;
END;
/

-- Consultas de validación (se pueden ejecutar aparte)
PROMPT
PROMPT === CONTENIDO DE REGISTERED_STUDENTS ===
SELECT * FROM registered_students ORDER BY registration_id;

PROMPT
PROMPT === CONTENIDO DE TEMP_TABLE ===
SELECT * FROM temp_table ORDER BY id;