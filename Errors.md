I try to make the errors as easy to understand as possible, but sometimes they might be a bit complex or misleading for one reason or another.

### Request errors

 - **`System.InvalidOperationException: No mapping exists from object type Dapper.SqlMapper+DapperRow`**
   - This means one of your @params values is incorrect, perhaps you didn't go deep enough into an object. For instance, this was reported when a user had a query like `createUserId in @user` rather than `createUserId in @user.id`
