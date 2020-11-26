# Core Changes

This page maintains the log of all the core changes that we made in the core code of edx-platform.

**Documenting a Core Change**

## Change Title ([PR](https://github.com/OmnipreneurshipAcademy/edx-platform/pull/XX)) ([LP-XXXX](https://philanthropyu.atlassian.net/browse/LP-XXXX))
1. Describe Core Changes. (Add core file paths)
2. Why this core change is inevitable?
3. Why you can't move this change to **openedx/adg**?


***

## 1. Registration form Customisation ([PR](https://github.com/OmnipreneurshipAcademy/edx-platform/pull/20)) ([LP-2439](https://philanthropyu.atlassian.net/browse/LP-2439))
1. Updated registration form as per the requirements by the ADG team. [Here](https://www.figma.com/file/ZcJYkDGaxDw0I42H1DYvZX/ADG-Phase-1?node-id=1604%3A3413) is the link to the design document.

> **_lms/static/js/student_account/views/RegisterView.js_** removed line which was adding 'hidden' class using `$('.optional-fields').addClass('hidden');`

> **_openedx/core/djangoapps/user_authn/views/login_form.py_** Updated import to use overridden RegistrationFormFactory

> **_openedx/core/djangoapps/user_authn/views/register.py_** Updated import to use overridden RegistrationFormFactory

> **_openedx/core/djangoapps/user_authn/views/tests/test_register.py_** updated RegistrationViewTest.setUp to patch the overridden RegistrationFormFactory


2. Overridden the form factory to avoid core changes and just changed imports to use the overridden form factory, updated tests so that test can pass as per the core configuration and lastly updated RegisterView.js to remove a class on optional fields.

3. * Needed to use the same views for registration and design didn't required any customisation so used that by just importing new form factory.
   * Removed redundant class which was hiding elements in RegisterView.js

***
## 2. ADG Testing pieline ([PR](https://github.com/OmnipreneurshipAcademy/edx-platform/pull/25)) ([LP-2431](https://philanthropyu.atlassian.net/browse/LP-2431))
1. Added new method `pytest_collection_modifyitems` in `edx-platform/conftest.py` from **line # 38 to 58**

**Reason:** This method is necessary to skip edx tests that are failing. This method cannot be created in any other file.

2. Updated `edx-platform/codecov.yml`

**Reason:** `codecov.yml` contains configuration for coverage reporting. Its configurations are updated as per ADG needs. This file cannot be moved to any other location.
***

## 3. Send all OTB emails using mandrill templates ([PR](https://github.com/OmnipreneurshipAcademy/edx-platform/pull/31)) ([LP-2418](https://philanthropyu.atlassian.net/browse/LP-2418))
In this PR we send all edx out of the emails using our Mandrill templates as edx is already sending those emails using [edx-ace](https://github.com/edx/edx-ace) so we aren't removing this implementation as we don't want to break edx unit tests for that we added an implementation that check(is_testing_environment) if server is running in testing environment or local or production environment. 
### List of core changes
1. Change `AUTOMATIC_AUTH_FOR_TESTING` setting in `lms/envs/devstack.py` at **line#323** to send account activation email on local server.
2. Added account activation email in `openedx/core/djangoapps/user_authn/views/register.py > def create_account_with_params()` method from **line#222-225**
3. Added reset/change password email in `openedx/core/djangoapps/user_authn/views/password_reset.py > def save()` method from **line#186-189**
4. Added enrollment invitation email `lms/djangoapps/instructor/enrollment.py > def enroll_email()` from **line#163-166 and line#175-178**
5. Added following changes in `common/djangoapps/student/views/management.py`
   1. Added required imports from **line#45-50**
   2. Added enrollment email in `def change_enrollment()` from **line#369-370**
   3. Added email change verification email in `def do_email_change_request()` from **line#681-684**
   4. Added email change confirmation emails in `def confirm_email_change()` from l**ine#792-795** and **line#808-811**

***

## 4. Pytest fitxture added in root conftest.py file
A pytest fitxture `mute_signals` is added in root conftest.py file so that it can be used explicitly in ADG tests where required.
- /conftest.py (61 - 79)
##### Why this core change is inevitable? Why you can't move this change to `philu_overrides`?
The best place for fixtures which you want to use in any ADG app is conftest.py file at root.
##### Link of the ticket?
[LP-2447](https://philanthropyu.atlassian.net/browse/LP-2447)
##### Link of the PR?
[PR](https://github.com/OmnipreneurshipAcademy/edx-platform/pull/34)


***

## 5. Sign-in and Forgot password ([PR](https://github.com/OmnipreneurshipAcademy/edx-platform/pull/49)) ([LP-2348](https://philanthropyu.atlassian.net/browse/LP-2348)) [LP-2349](https://philanthropyu.atlassian.net/browse/LP-2349)
1. Updated form placeholders, instructions and labels as required by the designs [here](https://www.figma.com/file/ZcJYkDGaxDw0I42H1DYvZX/ADG-Phase-1?node-id=1604%3A1959)

> **_lms/static/js/student_account/views/LoginView.js_** updated success message for forgot password

> **_openedx/core/djangoapps/user_authn/views/login_form.py_** Overridden the `get_login_session_form` method.

> **_openedx/core/djangoapps/user_authn/views/password_reset.py_** Overridden the `get_password_reset_form` method.

> **_webpack.common.config.js_** Updated path to `PasswordResetConfirmation` react component as we have overridden and moved it to adg directory


2. Form needed updates and did those updates in overridden form and used that in place of core forms, Success message was loaded from a backbone view as it was hard coded so had to do core change, Path must be changed for the component as we have overridden it.

3. * Overridden methods in adg directory to use those I had to do a few core changes
   * Overridden react component and also had to override the path to that.
   * Success message was hard coded so had to change that in core file.


***

## 6. Next Change Goes Here