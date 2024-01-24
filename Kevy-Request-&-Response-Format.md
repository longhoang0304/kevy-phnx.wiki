# Overview
- Kevy format is in a key-value pair.
- The key is also called directive
- All the directives start with hash sign `#` and followed by derective type.
- Example:
  - `#c`: is the directive to specify a kevy command
  - `#s`: is the directive for string value
  - `$c`: invalid directive
- A key-value pair is separated by a colon `:` and must end with `\r\n`
- Example: SET 
  - `#c:set`: set command
  - `#s:hello`: a string with value hello, in this case, it's a key of the set command
  - `#s:world`: a string with value world
- THere are 2 special derectives used for signal.

# Derectives overview list
- `#<len>c`: Command, where len is the string's length.
- `#<len>s`: String, where len is the string's length.
- `#<len>e`: Error, where len is the error's length.
- `#b`: Boolean
- `#n`: Number - 128bit (i128)
- `#d`: Decimal - 64bit (f64)
- `#?`: Nil value.
- `#<elements>l`: List, where element is the number of elements in the list. Element in the list can have mixed type. You cannot have list in list.
- `#le-<len>s`: List element, string type
- `#le-<len>e`: List element, error type
- `#le-b`: List element, bool type
- `#le-n`: List element, num type
- `#le-?`: Nil type
- `#?`: Request ID. Used for async request.
- `#!`: Response for a given request ID. Used for async response.
- `?`: Request signal - Special derective
- `!`: Response signal - Special derective

# Derectives
## Command
```
#<len>c:<command_name>\r\n
```
- Tell the Kevy server which command you want the server to do
- The commane name is case-insensitive
- Command name cannot have space in it
- `len` is a required argument for command derective, it tells the client how big a command is.
- Maximum `len`'s value is 10 and it cannot be lower than 1.

## String
```
#<len>s:<value>\r\n
```
- String value
- Used in Kevy request / response.
- The value is case-sensitive
- Unicode is supported for string value
- `len` is a required argument for string, it tells the server/client how big a string is.
- `len` value must be greater than 1.
- `len` maximum value by default is 134,217,728; which is 128MB. You can increase this limit by using the builder or config file.

## Error
```
#<len>e:<value>\r\n
```
- Error value
- You cannot use this derective directly. The request will be rejected by server immediately.
- This directive is used by server to return an error to client.
- `len` is a required argument for string, it tells the client how big a string is.
- `len` value must be greater than 1.
- `len` maximum value by default is 134,217,728; which is 128MB. You can increase this limit by using the builder or config file.
- CAUTION: If you set the len limit too big, your computer might crash.

## Boolean
```
#b:[0|1]\r\n
```
- Boolean value
- Used in Kevy response. If your request is sent with this derective, it will be rejected.
- Boolean value only has 1 byte.
  - 1 - true / ok
  - 0 - false / not ok
  - other value - invalid value
- Usually, this derective will go with Error derective

# Kevy Request Format
```
?\r\n # Request Signal
#3c:SET\r\n # Command
#5s:hello\r\n # Arg - Key
#5s:world\r\n # Arg - Value
```
- Every Kevy request must start with question mark `?` and followed by `\r\n`, which is known as a request signal.
- If the request signal is not found, Kevy will reject this request and return an error: `INVALID REQUEST`.
- After the request signal, it must be followed by command derective `#c`.
- Then, the request will be followed by required arguments of the given command.

# Kevy Response
- Every Kevy response must start with exclamation mark `!` a.k.a Response Signal.
- If the response signal is not found, Kevy will reject this response and return an error: `INVALID RESPONSE`.
- Unlike Kevy Request, Kevy Response will not be followed by command derective.
- However, there are 2 cases for Kevy Response

## Kevy Response For Sync Request
```
!\r\n # Response Signal
#11s:Hello World\r\n # Return value for sync get command
```
- You will have an return value right after the signal.

## Kevy Response For Async Request

```
!\r\n
#?:1\r\n # Arg - Request ID for your request

---

!\r\n
#!:1\r\n # Response for request with requested ID = 1
#11s:Hello World\r\n Return value for async get command

```
- You will receive 2 responses from the server:
- The first one will contain derective `#?` right after the command derective. It shows you the request id, you should keep it to get value later.
- THe second one will contain derective `#!` - response for request id derective. Use this ID and the previous ID to get your response.
