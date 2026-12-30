# Creating a Temporary Linux User with an Expiry Date

## Objective

Provide limited-duration access for a developer on the Nautilus project by creating a temporary user account with an expiry date.

## Environment

- Application server in the Stratos Datacenter
- Access: SSH from the jump host
- User: `ammar`
- Account expiry date: 2027-02-17

## Implementation

Connect to the application server from the jump host by SSH, then create the temporary user:

```bash
sudo useradd -m -e 2027-02-17 ammar
```

The username is lowercase, and `-e 2027-02-17` sets the account expiry date.

### Screenshots

Creating the temporary user and verifying the account expiry:

![Creating the temporary user with expiry date](images/01-create-temporary-user-with-expiry.png)

## Validation

Verify the user and account expiry:

```bash
id ammar
sudo chage -l ammar
```

The account expires on Feb 17, 2027.

## Skills Demonstrated

- Linux user administration
- Temporary account management
- Account expiry with `useradd -e` and `chage`
- SSH access through a jump host
