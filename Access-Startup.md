# Access Startup

The Access Startup service is at the root of all services. It allows you to run different Access services (as well as boot Access itself) and change some system configurations.

When run, Access Startup is very smart and efficient in scanning the system environment. It will notify you whether some libraries aren't installed and will install them automatically as well as notify you whether the `FileUploadsLimit` `.env` variable is set or not. (For more information on the `FileUploadsLimit` `.env` variable, see [[here|Set-up Guide]])

## Startup Routes

### Access Boot

This option will actually run [`main.py`](https://github.com/Prakhar896/Access/blob/main/main.py) and boot up the Flask web application. After activating and doing some processing, the system will serve HTTP content on the `RuntimePort` that was set in the `.env` file.

![bootExample](https://github.com/Prakhar896/Access/blob/main/assets/wiki/setupGuidePage/bootExample.png?raw=true)

### Access Meta Settings

This option allows an admin to change some system configurations.

Options:

- Clear collected Access Analytics data
- Activate Access Analytics Recovery Mode sub-system (allows admin to repair damages to analytics database)
- Factory Reset System (clears all database files so you can use the system like fresh)
- Manage [Boot Authorisation Code](#boot-authorisation-code)

### Access CheckUp Service

This option will run the [`accessCheckUp.py`](accessCheckUp.py) service that will scan the entire system to make sure that everything is okay and that the system is safe to run. 

It will produce a set of **critical issues** (indicating that the system cannot be run) and/or **warnings** (the system can be run) that are detected.

Warnings are okay to ignore as they are generally solved by the system itself automatically.

However, critical issues are things that prevent the system from booting or may be an obstacle during runtime that can lead to a system crash. Access has been designed to be as *non*-crash-prone as possible, but some instances of critical issues cannot be avoided by in-built error prevention measures. As much as possible, the system does try to notify you about critical issues here and there, but this service congregates them into one report for you.

### Access Analytics Data Crunching

NOTE: This can only be run if `AccessAnalyticsEnabled` is set to `True` in the `.env` file. See [[Set-up Guide]] for more information.

This option allows the admin to run a data analysis function which will go through all collected analytics data and will synthesise and display a text report for the admin to understand how the system is used. The admin can also choose to save the report into a file if they want to do so.

The file is saved in a directory called `analyticsReports` in the root `Access` directory. For more information about Access Analytics, see its page in this wiki.

### System Update Guide

This option will output a chunk of text that will guide the admin with the steps to update the system to a newer version. It basically provides information on how to use the Access Updater service (whose code is in `updater.py`), which makes updating Access a piece of cake.

![Startup Main Menu](https://github.com/Prakhar896/Access/blob/main/docs/img/startupMainMenuUpdated.png?raw=true)
> ABOVE: A screenshot of the main menu of the Access Startup service

## Boot Authorisation Code

The Boot Authorisation Code is a security measure that is in place to prevent the system from booting up if the code is not correct. This is to prevent the system from being booted up accidentally or by a person who is not the admin.

If set, whenever Access is booted up, the system will ask for the code before beginning its boot pre-processing and system initialisation processes. If incorrect, the boot will be aborted.

This code can be set/deleted/updated via the Access Meta Settings option in the [Access Startup menu](#access-startup).

By default, no boot authorisation code is set.

This code is also sometimes used by some admin-only endpoints to verify that the client sending a request to the endpoint is the admin. For example, the Certificate Renewal endpoint (accessed at `${origin}/certManagement/renewal?certID=<ID of target certificate that was revoked>&bootAuthCode=<boot authorisation code of system>`). The use of these endpoints require the setting of this code; hence, you would have to set one if you wish to use them.

![Boot Authorisation Code Prompt Screenshot](https://github.com/Prakhar896/Access/blob/main/docs/img/authCodeScreenshot.png?raw=true)

> ABOVE: A screenshot of the boot authorisation code prompt