# getp_string - v1.2.0

- Author: Leonardo Alves.
- reviewed by: Leonardo Alves.
- Linked: (issue #30) (pr #33).

## Description

The function `getp_string` is used to get the phrase of any MyString object. 

## Signature

`char* getp_string (struct MyString object_string);`.

## Expected results

### Success

- Returns `char*` with phrase if is not `null`.

### Failure

- Returns `null terminator` with phrase if `null`. 

## Example of usage

```c
struct MyString name;
initwp_string(&name, "foo");

printf("%s", getp_string(name));

del_string(&name);
```