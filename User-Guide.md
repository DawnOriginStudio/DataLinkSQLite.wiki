# DataLinkSQLite Plugin User Guide

## Installation

### Requirements
- Unreal Engine 5.3 or later
- Visual Studio 2019 or later (for C++ projects)

### Installation Steps
1. Close your Unreal Engine project if it's open
2. Download the DataLinkSQLite plugin from the Unreal Engine Marketplace or Fab.com website
3. Extract the plugin to your project's `Plugins` folder
   - If the `Plugins` folder doesn't exist, create it in your project's root directory
4. Open your project and enable the plugin:
   - Navigate to Edit → Plugins
   - Find "DataLinkSQLite" in the Database category
   - Check the "Enabled" box
5. Restart the editor when prompted

## Getting Started

### Creating a Database Connection

#### Blueprint
1. Add a "Create SQLite Connection" node to your Blueprint
2. Specify the database file path (use the "Game/Content" folder for persistent storage)
3. Connect the output pin to store the connection reference

```
Database Path Example: "SavedData/GameDatabase.db"
```

#### C++
```cpp
#include "DataLinkSQLite.h"

// Create a connection
USQLiteConnection* SQLiteConnection = UDataLinkSQLiteLibrary::CreateSQLiteConnection(TEXT("SavedData/GameDatabase.db"));
```

### Creating Tables

#### Blueprint
1. Use the "Execute SQL Query" node with your connection reference
2. Enter your CREATE TABLE SQL statement

#### C++
```cpp
FString CreateTableQuery = TEXT("CREATE TABLE IF NOT EXISTS Players (ID INTEGER PRIMARY KEY, Name TEXT, Score INTEGER, LastPlayed TEXT)");
bool Success = SQLiteConnection->ExecuteQuery(CreateTableQuery);
```

## Basic Operations

### Inserting Data

#### Blueprint
1. Use the "Execute SQL Query" node
2. Enter an INSERT SQL statement

#### C++
```cpp
FString InsertQuery = TEXT("INSERT INTO Players (Name, Score, LastPlayed) VALUES ('Player1', 100, '2023-05-15')");
bool Success = SQLiteConnection->ExecuteQuery(InsertQuery);
```

### Querying Data

#### Blueprint
1. Use the "Execute SQL Query" node with the "Get Results" option enabled
2. Connect the "Results" output pin to process the returned data

#### C++
```cpp
FString SelectQuery = TEXT("SELECT * FROM Players WHERE Score > 50");
FSQLiteQueryResult Result;
bool Success = SQLiteConnection->ExecuteQueryAndGetResults(SelectQuery, Result);

// Process results
for (FSQLiteRow& Row : Result.Rows)
{
    FString PlayerName = Row.GetString(TEXT("Name"));
    int32 PlayerScore = Row.GetInt(TEXT("Score"));
    // Process data
}
```

### Updating Data

#### Blueprint
1. Use the "Execute SQL Query" node
2. Enter an UPDATE SQL statement

#### C++
```cpp
FString UpdateQuery = TEXT("UPDATE Players SET Score = 150 WHERE Name = 'Player1'");
bool Success = SQLiteConnection->ExecuteQuery(UpdateQuery);
```

### Deleting Data

#### Blueprint
1. Use the "Execute SQL Query" node
2. Enter a DELETE SQL statement

#### C++
```cpp
FString DeleteQuery = TEXT("DELETE FROM Players WHERE Name = 'Player1'");
bool Success = SQLiteConnection->ExecuteQuery(DeleteQuery);
```

## Advanced Features

### Transactions

Use transactions when performing multiple operations that should be treated as a single unit:

#### Blueprint
1. Begin Transaction: Use the "Begin Transaction" node
2. Execute your queries
3. Commit or Rollback: Use "Commit Transaction" or "Rollback Transaction" nodes

#### C++
```cpp
SQLiteConnection->BeginTransaction();

bool AllOperationsSuccessful = true;
// Perform multiple operations
AllOperationsSuccessful &= SQLiteConnection->ExecuteQuery(Query1);
AllOperationsSuccessful &= SQLiteConnection->ExecuteQuery(Query2);

if (AllOperationsSuccessful)
{
    SQLiteConnection->CommitTransaction();
}
else
{
    SQLiteConnection->RollbackTransaction();
}
```

### Prepared Statements

For better performance and security when executing similar queries multiple times:

#### Blueprint
1. Create Prepared Statement: Use the "Prepare Statement" node
2. Bind parameters: Use the "Bind Parameter" nodes
3. Execute: Use the "Execute Prepared Statement" node

#### C++
```cpp
FSQLitePreparedStatement PreparedStatement;
SQLiteConnection->PrepareStatement(TEXT("INSERT INTO Players (Name, Score) VALUES (?, ?)"), PreparedStatement);

// Execute multiple times with different values
PreparedStatement.BindText(1, TEXT("Player1"));
PreparedStatement.BindInt(2, 100);
PreparedStatement.Execute();

PreparedStatement.BindText(1, TEXT("Player2"));
PreparedStatement.BindInt(2, 200);
PreparedStatement.Execute();

PreparedStatement.Finalize();
```

### Asynchronous Operations

For operations that shouldn't block the game thread:

#### Blueprint
1. Use the "Execute Async Query" node
2. Connect the "On Complete" event to handle the results

#### C++
```cpp
SQLiteConnection->ExecuteAsyncQuery(Query, [](bool Success, const FSQLiteQueryResult& Result)
{
    // Handle results
});
```

## Best Practices

1. **Close Connections**: Always close database connections when no longer needed
   ```cpp
   SQLiteConnection->Close();
   ```

2. **Use Transactions**: Wrap multiple related operations in transactions

3. **Use Prepared Statements**: For repeated queries or queries with user input

4. **Error Handling**: Always check return values and handle errors
   ```cpp
   if (!Success)
   {
       UE_LOG(LogTemp, Error, TEXT("Database error: %s"), *SQLiteConnection->GetLastError());
   }
   ```

5. **Database Location**:
   - For saved games: Use the project's saved directory
   - For read-only data: Package in the content directory

6. **Optimize Queries**: Use indexes for frequently queried columns
   ```sql
   CREATE INDEX idx_player_name ON Players(Name);
   ```

## Troubleshooting

### Common Issues

1. **Plugin Not Found**
   - Ensure the plugin is in the correct directory
   - Check that it's enabled in the Plugins menu

2. **Cannot Open Database**
   - Verify the path is correct
   - Check file permissions
   - Ensure the directory exists

3. **Query Errors**
   - Check SQL syntax
   - Verify table and column names
   - Look for missing quotes around text values

4. **Performance Issues**
   - Use indexes for frequently queried columns
   - Use prepared statements for repeated queries
   - Consider using transactions for bulk operations
