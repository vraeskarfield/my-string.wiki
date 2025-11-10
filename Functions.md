# 1. getp_string - v1.2.0

- Author: Leonardo Alves.
- reviewed by: Leonardo Alves.
- Linked: (issue #30) (pr #33).

## 1.1. Description

The function `getp_string` is used to get the phrase of any MyString object. 

## 1.2. Signature

`char* getp_string (struct MyString object_string);`.

## 1.3. Expected results

### 1.3.1. Success

- Returns `char*` with phrase if is not `null`.

### 1.3.2. Failure

- Returns `null terminator` with phrase if `null`. 

## 1.4. Example of usage

```c
struct MyString name;
initwp_string(&name, "foo");

printf("%s", getp_string(name));

del_string(&name);
```

---


# isequal_string - v1.2.0

- Author: Leonardo Alves.
- reviewed by: Leonardo Alves.
- Linked: (issue #35) (pr #36).

## Description

The function `isequal_string` is used to compare a MyString object and a char pointer. 

## Signature

`int isequal_string (struct MyString object_string, char *phrase);`.

## Expected results

### Success

- Returns 1 to true.

### Failure

- Returns 0 to false. 

## Example of usage

```c
struct MyString name;
initwp_string(&name, "foo");

if(isequal_string(name, "foo")) {
   printf("Is foo\n");
} else {
   printf("Is not foo\n");
}

del_string(&name);
```