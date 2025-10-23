SET SERVEROUTPUT ON;
SET LINESIZE 200;
SET PAGESIZE 50;

DECLARE
    /* Declaración de variables para almacenar información acerca de los estudiantes que cursan la especialidad de Historia */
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
        
        -- Salida del bucle cuando no hay más filas por recuperar
        EXIT WHEN c_HistoryStudents%NOTFOUND;
        
        /* Procesa las filas recuperadas. En este caso matricula a cada estudiante en Historia 301, insertándolo en la tabla registered_students.
Registra también el nombre y el apellido en la tabla temp_table */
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

