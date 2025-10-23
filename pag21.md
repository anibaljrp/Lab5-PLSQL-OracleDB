SET SERVEROUTPUT ON;
SET LINESIZE 200;
SET PAGESIZE 50;

DECLARE
    -- Cursor para recuperar la información sobre los estudiantes de Historia
    CURSOR c_HistoryStudents IS
        SELECT id, first_name, last_name
        FROM students
        WHERE major = 'History';
        
    -- Declaración del registro para almacenar información extraída
    v_StudentData c_HistoryStudents%ROWTYPE;
    
BEGIN
    DBMS_OUTPUT.PUT_LINE('=== PROCESANDO ESTUDIANTES DE HISTORIA (USANDO WHILE) ===');
    DBMS_OUTPUT.PUT_LINE('');
    
    -- Abre el cursor e inicializa el conjunto activo
    OPEN c_HistoryStudents;
    
    -- Recupera la información del primer estudiante
    FETCH c_HistoryStudents INTO v_StudentData;
    
    -- El bucle continúa mientras haya más filas que extraer
    WHILE c_HistoryStudents%FOUND LOOP
        /* Procesa las filas recuperadas. En este caso matricula a cada estudiante 
           en Historia 301, insertándolo en la tabla registered_students. 
           Registra también el nombre y el apellido en la tabla temp_table */
        INSERT INTO registered_students (registration_id, students_id, department, course)
            VALUES (seq_registered_students.NEXTVAL, v_StudentData.id, 'HIS', 301);
        
        INSERT INTO temp_table (id, num_col, char_col)
            VALUES (seq_temp_table.NEXTVAL, v_StudentData.id, v_StudentData.first_name || ' ' || v_StudentData.last_name);
        
        DBMS_OUTPUT.PUT_LINE('Procesado: ' || v_StudentData.first_name || ' ' || v_StudentData.last_name || ' (ID: ' || v_StudentData.id || ')');
        
        -- Recuperar la fila siguiente. La condición %FOUND se comprobará antes de que el bucle continúe
        FETCH c_HistoryStudents INTO v_StudentData;
        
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