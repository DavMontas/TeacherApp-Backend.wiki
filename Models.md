type User struct {
    ID           uuid.UUID `json:"id" db:"id"`
    Name         string    `json:"name" db:"name"`
    Email        string    `json:"email" db:"email"`
    PasswordHash string    `json:"password_hash" db:"password_hash"`
    Role         Role      `json:"role" db:"role"`
    CreatedAt    time.Time `json:"created_at" db:"created_at"`
}
