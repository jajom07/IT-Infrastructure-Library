# Logging Integration Guide

## Quick Reference for Adding Logs to Controllers

### Copy-Paste Template for Controllers

#### 1. Add Import at Top
```php
use App\Services\ActivityLogger;
```

#### 2. In Store Method
```php
// After successful creation
$record = Model::create($validated);

ActivityLogger::logCreate(
    'ModelName',                    // e.g., 'Incident', 'Problem'
    $record->id,
    'Maelezo ya action',            // e.g., 'Incident imeundwa'
    $validated                       // Data that was created
);

return redirect()->route(...)->with('success', '...');
```

#### 3. In Update Method
```php
// Get old values
$oldValues = $record->only(array_keys($validated));

// Update
$record->update($validated);

// Log with before/after
ActivityLogger::logUpdate(
    'ModelName',
    $record->id,
    'Maelezo ya update',
    [
        'before' => $oldValues,
        'after' => $record->fresh()->only(array_keys($validated))
    ]
);

return redirect()->route(...)->with('success', '...');
```

#### 4. In Destroy Method
```php
// Store data before deleting
$recordData = $record->toArray();
$name = $record->name; // or relevant field

// Delete
$record->delete();

// Log
ActivityLogger::logDelete(
    'ModelName',
    $record->id,
    'Rekodi ilifutwa',
    $recordData
);

return redirect()->route(...)->with('success', '...');
```

#### 5. Error Handling
```php
try {
    // Some operation
} catch (Exception $e) {
    ActivityLogger::logError(
        'Himayana: ' . $e->getMessage(),
        'ModelName',
        $id ?? null
    );
    
    return redirect()->back()
        ->with('error', 'Himayana iliotokea');
}
```

---

## Controllers to Update

### Priority 1 (Critical)
- [ ] `IncidentController` - Main CRUD operations
- [ ] `ProblemController` - Main CRUD operations
- [ ] `UserController` - User management

### Priority 2 (Important)
- [ ] `ProblemCategoryController` - Category management
- [ ] `SlaConfigurationController` - SLA management

### Status
- [x] DepartmentController - ✅ Already integrated

---

## Testing

### 1. Run Migration
```bash
php artisan migrate
```

### 2. Perform Operations
- Create a new record
- Update an existing record
- Delete a record

### 3. View Logs
- Visit `/logs` in browser
- Check if activities are logged
- Verify user and model tracking

### 4. Check Database
```sql
SELECT * FROM activity_logs ORDER BY created_at DESC;
```

---

## Customization

### Custom Log Levels
```php
ActivityLogger::log(
    action: 'custom_action',
    modelType: 'Incident',
    modelId: $incident->id,
    description: 'Custom description',
    level: 'critical'  // info, warning, error, critical
);
```

### Detailed Changes
```php
ActivityLogger::logUpdate(
    'Incident',
    $incident->id,
    'Status changed to ' . $incident->status,
    [
        'before' => ['status' => $oldStatus, 'assigned_to' => $oldUser],
        'after' => ['status' => $newStatus, 'assigned_to' => $newUser]
    ]
);
```

---

## Verification Checklist

- [x] ActivityLog model exists
- [x] ActivityLogger service exists
- [x] LogsController created
- [x] Routes configured
- [x] Views created
- [x] Sidebar link added
- [x] DepartmentController has logging
- [x] No PHP errors in code
- [ ] Database migration run
- [ ] Test logging works
- [ ] Add logging to other controllers

---

## Troubleshooting

### Logs not showing in database?
1. Run migration: `php artisan migrate`
2. Verify user is authenticated
3. Check Activity log table exists: `php artisan tinker`
   ```php
   DB::table('activity_logs')->count()
   ```

### Getting "Class not found" error?
1. Verify import at top: `use App\Services\ActivityLogger;`
2. Check file paths are correct
3. Run `composer dump-autoload`

### User null in logs?
1. Make sure you're logged in when testing
2. Check if `Auth::id()` is working
3. Pass user_id manually if needed:
   ```php
   ActivityLog::create([
       'user_id' => auth()->id(),
       ...
   ]);
   ```
