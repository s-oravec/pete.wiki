# Configuration over Convention

Use Pete's Configuration over Convention mode when you want

* run test on different data sets - reusable test cases/scripts
* split responsibilities for creation of data and code

# Tutorial

## Prereq

[Installation](https://github.com/principal-engineering/pete/wiki/Installation) Pete in Oracle's sample SCOTT schema

## 1. Create tested function

Create some function to test and make at least my favourite error and forget to return result from function
  
````
create or replace function get_salary(a_deptno_in in emp.sal%type) return number
as
begin
  select sum(sal)
    into l_result
    from emp
   where deptno = a_deptno_in;
end;
/
````

## 2. Define PL/SQL block in Pete's configuration

