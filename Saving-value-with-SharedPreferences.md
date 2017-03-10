# Introduction
Shared Preferences allows to keep preferences in the form of key-value pairs.
Data in Shared Preferences will be persistent even though user closes the application.

## Handle Shared Preferences 
We can create or access data to/from file in following method:
- getSharedPreferences()
- getPreferences()

## Initialization
We need an editor to edit and save the changes in shared preferences.

    SharedPreferences preferences = getSharedPreferences("LoginInfo", Context.MODE_PRIVATE);
    SharedPreferences.Editor editor = preferences.edit();
       
## Storing Data
    editor.putString("name", name.getText().toString());
    editor.putString("passkey", pass.getText().toString());
    editor.commit();

## Retrieving Data
    preferences.getString("name"," ");
    preferences.getString("passkey"," ");

## Clearing or Deleting Data
    editor.remove("name"); // will delete key name
    editor.remove("passkey"); // will delete key passkey
    editor.commit(); // commit changes

    editor.clear();
    editor.commit(); // commit changes

- `remove("key_name")` is used to delete that particular value.
- `clear()` is used to remove all data

## Difference between Commit and Apply

From [documentation](https://developer.android.com/reference/android/content/SharedPreferences.Editor.html):
`Commit`: 

## Example
This is simple [example](https://github.com/SatanPandeya/Shared-Preference-Demo) using Shared Preferences to save and retrieve data.
## References 
- https://developer.android.com/reference/android/content/SharedPreferences.html
- http://www.journaldev.com/9412/android-shared-preferences-example-tutorial 