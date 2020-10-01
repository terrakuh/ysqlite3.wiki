# Crypt File
## Registering the VFS
### In Code
```cpp
#include <ysqlite3/vfs/crypt_file.hpp>
#include <ysqlite3/vfs/sqlite3_file_wrapper.hpp>
#include <ysqlite3/vfs/sqlite3_vfs_wrapper.hpp>

using namespace ysqlite3;
vfs::register_vfs(std::make_shared<vfs::sqlite3_vfs_wrapper<vfs::crypt_file<vfs::sqlite3_file_wrapper>>>(
                      vfs::find_vfs(nullptr), "crypt-vfs"),
                  false);
```

## Opening a Database
```cpp
database db;
db.open("test.db", open_flag_readwrite | open_flag_create, "crypt-vfs");

// this is REQUIRED when the database is first opened, before any other action!
db.set_reserved_size(vfs::crypt_file_reserve_size());
```

## Encryption
### Encrypted/New Database
Before any data can be read from an encrypted database the key and cipher must be set:

```cpp
db.execute(R"(

PRAGMA key="x'646f6e27742074656c6c20616e796f6e65203a29'";
PRAGMA cipher="aes-256-gcm";

)");
```

Available ciphers are:
- `null` which does not encrypt
- `aes-128-gcm`, `aes-192-gcm` and `aes-256-gcm`

Available key formats:
- `r` for a raw key (*no escape characters supported*)
- `x` for a hex key

### Existing Plain-Text Database
```cpp
db.execute(R"(

PRAGMA crypt_transformation=1;
PRAGMA key="r'password123'";
PRAGMA cipher="aes-256-gcm";
VACUUM;
PRAGMA crypt_transformation=1;

)");
```

### Change Key/Cipher of an existing Database
```cpp
db.execute(R"(

PRAGMA key="r'old password'";
PRAGMA cipher="aes-128-gcm";

PRAGMA crypt_transformation=1;
PRAGMA key="r'new password'";
PRAGMA cipher="aes-256-gcm";
VACUUM;
PRAGMA crypt_transformation=1;

)");
```
