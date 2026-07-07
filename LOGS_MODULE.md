# Activity Logs Module

## Overview
Module ya Activity Logs ni inapokurekodi kila kitu kinachoendelea kwenye mfumo. Inasaada kutatua tatizo na kufahamu historia ya mabadiliko.

## Features

✅ **Automatic Activity Logging** - Kurekodi create, update, delete operations
✅ **Error Tracking** - Kurekodi errors na warnings
✅ **User Tracking** - Kuambatanisha kila action kwa mtumiaji
✅ **Change History** - Kurekodi mabadiliko ya zamani vs mpya
✅ **Filtering** - Kuchuja logs kwa user, action, date, level
✅ **IP Address Tracking** - Kurekodi IP address ya mtumiaji
✅ **User Agent** - Kurekodi browser/device information

## Database Structure

```
activity_logs
├── id
├── user_id → users.id
├── action (create, update, delete, view, error, warning)
├── model_type (Department, Incident, Problem, etc.)
├── model_id
├── description
├── changes (JSON - old and new values)
├── ip_address
├── user_agent
├── level (info, warning, error, critical)
├── created_at
└── updated_at
```

## Usage

### Using ActivityLogger Service

```php
use App\Services\ActivityLogger;

// Log a create action
ActivityLogger::logCreate(
    modelType: 'Department',
    modelId: $department->id,
    description: 'Idara ilifikiwa',
    data: $validated
);

// Log an update action
ActivityLogger::logUpdate(
    modelType: 'Department',
    modelId: $department->id,
    description: 'Idara ilisasishwa',
    changes: ['before' => $oldValues, 'after' => $newValues]
);

// Log a delete action
ActivityLogger::logDelete(
    modelType: 'Department',
    modelId: $department->id,
    description: 'Idara ilifutwa',
    data: $departmentData
);

// Log a view action
ActivityLogger::logView(
    modelType: 'Department',
    modelId: $department->id,
    description: 'Idara ilionekana'
);

// Log an error
ActivityLogger::logError(
    message: 'Himayana katika kutunza department',
    modelType: 'Department',
    modelId: $department->id
);

// Log a warning
ActivityLogger::logWarning(
    message: 'Jaribu kufuta department na watumiaji',
    modelType: 'Department',
    modelId: $department->id
);
```

### Generic Logging

```php
ActivityLogger::log(
    action: 'custom_action',
    modelType: 'Department',
    modelId: $department->id,
    description: 'Maelezo yenye kina',
    changes: ['any' => 'data'],
    level: 'info' // info, warning, error, critical
);
```

## Adding Logging to a Controller

### Example: UserController

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use App\Services\ActivityLogger;
use Illuminate\Http\Request;

class UserController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([...]);
        
        $user = User::create($validated);
        
        // Log the creation
        ActivityLogger::logCreate(
            'User',
            $user->id,
            'Mtumiaji ' . $user->name . ' ilifikiwa',
            $validated
        );
        
        return redirect()->route('users.index')
            ->with('success', 'Mtumiaji imeundwa');
    }

    public function update(Request $request, User $user)
    {
        $validated = $request->validate([...]);
        
        $oldValues = $user->only(array_keys($validated));
        
        $user->update($validated);
        
        // Log the update with before/after values
        ActivityLogger::logUpdate(
            'User',
            $user->id,
            'Mtumiaji ' . $user->name . ' ilisasishwa',
            ['before' => $oldValues, 'after' => $user->fresh()->only(array_keys($validated))]
        );
        
        return redirect()->route('users.index')
            ->with('success', 'Mtumiaji imesasishwa');
    }

    public function destroy(User $user)
    {
        $userData = $user->toArray();
        $user->delete();
        
        // Log the deletion
        ActivityLogger::logDelete(
            'User',
            $user->id,
            'Mtumiaji ilifutwa',
            $userData
        );
        
        return redirect()->route('users.index')
            ->with('success', 'Mtumiaji imefutwa');
    }
}
```

## Viewing Logs

### Routes Available

- `/logs` - View all logs with filtering options
- `/logs/{log}` - View detailed log entry
- `/logs/errors` - View only error logs
- `/logs/my-logs` - View your own activity logs

### Features in Logs Dashboard

1. **Statistics Cards** - Jumla, Leo, Errors, Warnings
2. **Advanced Filtering**
   - Search by description/model
   - Filter by action
   - Filter by level
   - Filter by date range
3. **Detailed View** - See full changes and system info
4. **Pagination** - Navigate through logs easily

## Log Levels

- **info** - Normal activities (create, update, view)
- **warning** - Potentially problematic actions (failed deletes, invalid operations)
- **error** - System errors and exceptions
- **critical** - Critical system failures

## Best Practices

1. **Always log important operations**
   - Data creation, updates, and deletions
   - Authorization failures
   - System errors

2. **Use descriptive messages**
   - Include model name and operation
   - Be clear in Swahili for easy understanding

3. **Include context data**
   - Store old and new values for auditing
   - Track changes to sensitive fields

4. **Handle errors gracefully**
   - Log errors as they occur
   - Include stack trace if critical

## Migration

The migration file has already been created at:
```
database/migrations/2026_06_04_114918_create_activity_logs_table.php
```

To run the migration:
```bash
php artisan migrate
```

## Models

- **ActivityLog** - Located at `app/Models/ActivityLog.php`
  - Relationships: `belongsTo(User)`
  - Scopes: `recent()`, `forUser()`, `forAction()`, `forModel()`, `forLevel()`, `fromDate()`, `toDate()`

## Services

- **ActivityLogger** - Located at `app/Services/ActivityLogger.php`
  - Static methods for easy logging
  - Automatic IP and user agent tracking
  - JSON storage of changes

## Controllers

- **LogsController** - Located at `app/Http/Controllers/LogsController.php`
  - Handles log viewing and filtering
  - Multiple views for different log types

## Views

- `resources/views/logs/index.blade.php` - All logs with filters
- `resources/views/logs/show.blade.php` - Detailed log view
- `resources/views/logs/errors.blade.php` - Error logs only
- `resources/views/logs/user.blade.php` - User's personal logs

## Troubleshooting

### Logs not appearing?

1. Check database migration: `php artisan migrate`
2. Verify `user_id` is set when logging
3. Check that `ActivityLogger` is imported in controller

### Need to clear old logs?

```php
// Artisan command to clear logs older than 90 days
ActivityLog::where('created_at', '<', now()->subDays(90))->delete();
```

## Future Enhancements

- [ ] Export logs to Excel/PDF
- [ ] Email notifications for errors
- [ ] Real-time activity feed
- [ ] Advanced analytics dashboard
- [ ] Integration with external monitoring systems
