### 📄 Users Table

```sql
CREATE TABLE IF NOT EXISTS users (
    id           bigserial PRIMARY KEY,
    email        citext UNIQUE NOT NULL,
    password     bytea NOT NULL,
    role         smallint,
    created_at   timestamp(0) with time zone NOT NULL DEFAULT NOW()
);

```

### 📄 User Profiles Table

``` sql
CREATE TABLE IF NOT EXISTS user_profiles (
    id               bigserial PRIMARY KEY,
    identification   varchar(255),
    first_name       varchar(255) NOT NULL,
    last_name        varchar(255) NOT NULL,
    created_at       timestamp(0) with time zone NOT NULL DEFAULT NOW(),
    user_id          bigint NOT NULL,
    CONSTRAINT       fk_user FOREIGN KEY (user_id) REFERENCES users(id)
);

```

### 📄 BankAccounts Table

```sql
CREATE TABLE IF NOT EXISTS bank_accounts (
    id                   bigserial PRIMARY KEY,
    bank_name            varchar(255) NOT NULL,
    bank_account_number  varchar(255) NOT NULL,
    user_profiles_id          bigint NOT NULL,
    created_at           timestamp(0) with time zone NOT NULL DEFAULT NOW(),
    CONSTRAINT           fk_profile FOREIGN KEY (user_profiles_id) REFERENCES user_profiles(id)
);

```

### 📄 AvailableDays Table 
```sql
CREATE TABLE IF NOT EXISTS available_days ( 
  id          bigserial PRIMARY KEY,
  user_id     bigserial NOT NULL,
  name        varchar(50) NOT NULL,
  CONSTRAINT  fk_profile FOREIGN KEY (user_id) REFERENCES users(id)
);

```

### 📄 AvailableHours
```sql
CREATE TABLE IF NOT EXISTS available_hours (
  id                  bigserial PRIMARY KEY,
  available_hours_id  bigserial NOT NULL,
  fromHour            - NOT NULL
  toHour              - not null
)

```