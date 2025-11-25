# Repro for issue 9509

## Versions

firebase-tools: v14.26.0<br>

## Notes

- You are going to need 2 accounts
- account-1 that has access to `PROJECT_ID_1`
- account-2 does not have access to `PROJECT_ID_1`

## Steps to reproduce

1. Run `cd test-dir`
2. Run `firebase login`
   - Log into account-1
3. Run `firebase init hosting --project PROJECT_ID_1`
4. Run `firebase logout`
5. Run `firebase login`
   - Log into account-2
6. Run `cd ../`
7. Run `bash cleartestdir.sh`
8. Run `cd test-dir`
9. Run `firebase init hosting` (NO PROJECT SPECIFIED)

```
$ firebase init hosting

     ######## #### ########  ######## ########     ###     ######  ########
     ##        ##  ##     ## ##       ##     ##  ##   ##  ##       ##
     ######    ##  ########  ######   ########  #########  ######  ######
     ##        ##  ##    ##  ##       ##     ## ##     ##       ## ##
     ##       #### ##     ## ######## ########  ##     ##  ######  ########

You're about to initialize a Firebase project in this directory:

  /PATH/9509/test-dir


=== Project Setup

First, let's associate this project directory with a Firebase project.
You can create multiple project aliases by running firebase use --add,


Error: Failed to get Firebase project PROJECT_ID_1. Please make sure the project exists and your account has permission to access it.
```
