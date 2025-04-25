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

### 📄 Profiles Table

``` sql
CREATE TABLE IF NOT EXISTS profiles (
    id               bigserial PRIMARY KEY,
    identification   varchar(255),
    first_name       varchar(255) NOT NULL,
    last_name        varchar(255) NOT NULL,
    created_at       timestamp(0) with time zone NOT NULL DEFAULT NOW(),
    user_id          bigint NOT NULL,
    CONSTRAINT       fk_user FOREIGN KEY (user_id) REFERENCES users(id)
);

```

### 📄 BankAccountDetail Table

```sql
CREATE TABLE IF NOT EXISTS bank_account_details (
    id                   bigserial PRIMARY KEY,
    bank_name            varchar(255) NOT NULL,
    bank_account_number  varchar(255) NOT NULL,
    created_at           timestamp(0) with time zone NOT NULL DEFAULT NOW()
);

```

### 📄 Profile_BankAccountDetail Table
``` sql
CREATE TABLE IF NOT EXISTS profile_bank_account_details (
    id                            bigserial PRIMARY KEY,
    profiles_id                   bigint NOT NULL,
    bank_account_details_id       bigint NOT NULL,
    CONSTRAINT       fk_profile FOREIGN KEY (profiles_id) REFERENCES profiles(id)
    CONSTRAINT       fk_bank_account_detail FOREIGN KEY (bank_account_details_id) REFERENCES bank_account_details(id)
);

```