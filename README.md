# Blockchain-Based Patient Data Security

A Django prototype that lets patients choose which hospitals can find their records. The application generates a SHA-256 block hash for each new profile and checks hospital permissions during searches.

**Stack** · Python · Django · MySQL · PyMySQL

## How it works

1. **Create a profile.** A patient enters a description of their condition and selects one or both hospitals in the [profile form](Secure/templates/CreateProfile.html).
2. **Record the profile.** The application creates a block from selected profile fields and the hospital access list. It stores the resulting hash alongside the patient record in MySQL.
3. **Filter search results.** A hospital searches by keyword. The application checks each matching record against its access list before displaying it.

For example, if a patient selects only Hospital 1, the same keyword search produces different results for the two hospitals.

| Search by | Keyword matches | Expected result |
| --- | --- | --- |
| Hospital 1 | Yes | Profile shown |
| Hospital 2 | Yes | Profile omitted |
| Either hospital | No | Profile omitted |

## Implementation

| Component | Source |
| --- | --- |
| Block creation and hashing | [`Blockchain` and `Block`](Secure/views.py#L1-L118) |
| Hospital access checks | [`PatientDataAccess`](Secure/views.py#L175-L202) |
| Profile creation and storage | [`CreateProfileData`](Secure/views.py#L203-L244) |
| Database schema | [`DB.txt`](DB.txt) |

The application starts a new in-memory chain for each profile. MySQL stores the records and their hashes. The prototype does not maintain a shared ledger or automatically verify later changes to the records.

## Local demonstration

Use **synthetic data only**. This project is an educational prototype for local use.

1. In a Python virtual environment, install Django and PyMySQL.
2. Run [`DB.txt`](DB.txt) on a local MySQL instance to create the `SecuringData` database and `patients` table.
3. Configure the local database connection in [Django settings](DataSecuring/settings.py) and the direct PyMySQL connections in [the views](Secure/views.py). Check that the template path points to your local `Secure/templates` directory.
4. From the repository root, run `python manage.py runserver` and open [the home page](http://127.0.0.1:8000/index.html).

## License

[MIT](LICENSE) · [Adithya Kakarla](https://github.com/Adithya17-star)
