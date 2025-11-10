# getp_string

The function `getp_string` is used to get the phrase of any MyString object. 

## Signature

`enum ErrorMyString getp_string(struct MyString object_string);`.

## Expected results

### Success

- Returns `char*` with phrase if is not `null`.
- Returns `null terminator` with phrase if `null`. 