Apparently all methods provided by Laravel as [described here](http://fideloper.com/laravel-multiple-database-connections) to set multiple connections on the same controller failed. A connection always "persists" over the other.

###Using multiple database

In your model, you can set the `$table` variable to `yourdatabase..tablename`. You can change all `tablenames` to `yourdatabase..tablename`, including raw queries.