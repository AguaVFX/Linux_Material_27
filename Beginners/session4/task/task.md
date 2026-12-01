# Task: Set Up a Team on a Linux Server

## Scenario

You are the system administrator of a small startup. A new server has been set up, and you need to create accounts and organize the team into groups. Run every step yourself in the terminal and check the result before moving on.

## Team

| User | Teams (groups) |
|------|----------------|
| `omar` | `backend`, `devops` |
| `layla` | `frontend` |
| `youssef` | `backend`, `frontend` |
| `nour` | `devops` |

## Part 1: Create the Accounts

1. Create the groups `backend`, `frontend`, and `devops`.
2. Create the four users from the table above, each with a home directory.
3. Set a password for each user.

## Part 2: Organize the Teams

4. Add each user to their groups according to the table.
5. Use `groups` or `id` to confirm the memberships of `omar` and `youssef`.
6. Open `/etc/group` and find the lines of the three groups. Write down which users appear in each one.

## Part 3: Investigate

7. Find the entry of `layla` in `/etc/passwd`. Write down her UID, GID, home directory, and shell.
8. Switch to `layla` using `su -`. Run `whoami` and `id`, then go back to your own user.

## Part 4: Changes

9. A new intern named `kareem` joins. Create the group `interns`, create the user `kareem` with a home directory, and make `interns` his primary group.
10. `youssef` moves to the backend team only. Remove him from `frontend`.
11. Try to delete the group `interns` while it is `kareem`'s primary group. Write down what happens.
12. `nour` leaves the company. Delete her account together with her home directory.
13. The `frontend` group is no longer needed. Delete it.


## Submission

Create a file named `answers.md` that contains:

- The commands you used for each step.
- The output of `id omar`, `id youssef`, and `id kareem` at the end.

