After cloning project:

1. Bundle install
2. Bin/rails db:create
3. cd db/migrate
4. Create table —> rails g model users first_name:string last_name:string email:string password:text 
5. Cd ../.. - go into main acebook directory
6. Then run bin/rails db:migrate
7. Should CREATE A USERS TABLE!
