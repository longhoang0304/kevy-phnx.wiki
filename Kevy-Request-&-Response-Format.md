# Overview
- Kevy format is in a key-value pair.
- The key is also called directive
- All the directives start with hash sign `#` and followed by directive type.
- Example:
  - `#c`: is the directive to specify a kevy command
  - `#s`: is the directive for string value
  - `$c`: invalid directive
- A key-value pair is separated by a colon `:` and must end with `\r\n`
- Example: SET 
  - `#c:set`: set command
  - `#s:hello`: a string with value hello, in this case, it's a key of the set command
  - `#s:world`: a string with value world
- THere are 2 special directives used for signal and 1 special derective for nil value. THese directives will not come with a value.

# Directives Index
- [`#<len>c`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#command): Command, where len is the string's length.
- [`#<len>s`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#string): String, where len is the string's length.
- [`#<len>e`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#error): Error, where len is the error's length.
- [`#b`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#boolean): Boolean
- [`#n`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#number): Number - 128bit (i128)
- [`#d`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#decimal): Decimal - 64bit (f64)
- [`#_`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#nil): Nil value - Special directive
- [`#l`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#list): List
- [`#le-<len>s`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#string-1): List element, string type
- [`#le-<len>e`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#error-1): List element, error type
- [`#le-b`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#boolean-1): List element, bool type
- [`#le-n`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#number-1): List element, num type
- [`#le-d`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#decimal-1): List element, decimal type
- [`#le-_`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#nil-1): Nil type
- [`#?`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#kevy-response-for-sync-request): Request ID. Used for async request.
- [`#!`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#kevy-response-for-sync-request): Response for a given request ID. Used for async response.
- [`?`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#kevy-request-format): Request signal - Special directive
- [`!`](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#kevy-response): Response signal - Special directive

# Directives
## Command
```
#<len>c:<command_name>\r\n
```
- Tell the Kevy server which command you want the server to do
- The commane name is case-insensitive
- Command name cannot have space in it
- `len` is a required argument for command directive, it tells the client how big a command is.
- Maximum `len`'s value is 10 and it cannot be lower than 1.

## String
```
#<len>s:<value>\r\n
```
- String type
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
- Error type
- You cannot use this directive directly. The request will be rejected by server immediately.
- This directive is used by server to return an error to client.
- `len` is a required argument for string, it tells the client how big a string is.
- `len` value must be greater than 1.
- `len` maximum value by default is 134,217,728; which is 128MB. You can increase this limit by using the builder or config file.
- CAUTION: If you set the len limit too big, your computer might crash.

## Boolean
```
#b:[0|1]\r\n
```
- Boolean type
- Used in Kevy response. If your request is sent with this directive, it will be rejected.
- Boolean value only has 1 byte.
  - 1 - true / ok
  - 0 - false / not ok
  - other value - invalid value
- Usually, this directive will go with Error directive

## Number
```
#n:<value>\r\n
```
- Number type
- Used in Kevy request/response
- Number value has 16 byte or 128 bits
- Number type is a _signed_ type

## Decimal
```
#d:<value>\r\n
```
- Decimal number type
- Used in Kevy request/response
- Decimal value has 8 byte or 64 bits
- Decimal value has double-precision

## Nil
```
#_\r\n
```
- Represent nil value
- Used in Kevy response

## List
```
#l:<element>\r\n
```
- Start of a list type
- Must be followed by a number of elements in a list
- Used in Kevy request/response
- Right after list directive, it must be list-element directive `#le-<xx>`
- Otherwise, it will be considered as an invalid request/response

## List Element
### String
```
#l:<element>\r\n
#le-<len>s:<value>\r\n
```
- Check [String](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#string)

### Error
```
#l:<element>\r\n
#le-<len>e:<value>\r\n
```
- Check [Error](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#error)

### Boolean
```
#l:<element>\r\n
#le-b:[0|1]\r\n
```
- Check [boolean](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#boolean)

### Number
```
#l:<element>\r\n
#le-n:<value>\r\n
```
- Check [Number](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#number)

### Decimal
```
#l:<element>\r\n
#le-d:<value>\r\n
```
- Check [Decimal](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#decimal)

### Nil
```
#l:<element>\r\n
#le-_\r\n
```
- Check [Nil](https://github.com/longhoang0304/kevy-phnx/wiki/Kevy-Request-&-Response-Format#nil)

# Kevy Request Format
```
?\r\n # Request Signal
#3c:SET\r\n # Command
#5s:hello\r\n # Arg - Key
#5s:world\r\n # Arg - Value
```
- Every Kevy request must start with question mark `?` and followed by `\r\n`, which is known as a request signal.
- If the request signal is not found, Kevy will reject this request and return an error: `INVALID REQUEST`.
- After the request signal, it must be followed by command directive `#c`.
- Then, the request will be followed by required arguments of the given command.

# Kevy Response
- Every Kevy response must start with exclamation mark `!` a.k.a Response Signal.
- If the response signal is not found, Kevy will reject this response and return an error: `INVALID RESPONSE`.
- Unlike Kevy Request, Kevy Response will not be followed by command directive.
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
- The first one will contain directive `#?` right after the command directive. It shows you the request id, you should keep it to get value later.
- THe second one will contain directive `#!` - response for request id directive. Use this ID and the previous ID to get your response.
