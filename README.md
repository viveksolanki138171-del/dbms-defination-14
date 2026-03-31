# dbms-defination-14
--Write a PL/SQL block using a cursor FOR loop to display name and the
basic salary of top 3 highest paid employees. (Use Cursor For Loop)
set serveroutput on
declare
cursor c1 is
select ename, basicsal from emp order by basicsal desc;
begin
for rec in c1 loop
exit when c1%ROWCOUNT > 3;
dbms_output.put_line('Name: ' || rec.ename || ' Salary: ' || rec.basicsal);
end loop;
end;
/
