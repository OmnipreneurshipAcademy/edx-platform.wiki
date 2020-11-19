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
> **_lms/envs/common.py_** Updated REGISTRATION_FIELD_ORDER

> **_lms/envs/production.py_** Updated AUTH_PASSWORD_VALIDATORS and added REGISTRATION_EXTRA_FIELDS.

> **_lms/static/js/student_account/views/RegisterView.js_** hide and show form elements and also implemented logic to show and hide company select field.

> **_lms/templates/student_account/register.underscore_** updated string and removed extra field from registration form

> **_openedx/core/djangoapps/user_authn/views/login_form.py_** Updated import to use overridden RegistrationFormFactory

> **_openedx/core/djangoapps/user_authn/views/register.py_** Updated import to use overridden RegistrationFormFactory

> **_openedx/core/djangoapps/user_authn/views/tests/test_register.py_** updated RegistrationViewTest.setUp to patch the overridden RegistrationFormFactory


2. Overridden the form factory to avoid core changes and just changed imports to use the overridden form factory, updated settings, updated string, updated tests so that test can pass as per the core configuration and lastly updated RegisterView.js as frontend needed this customisation.

3. * Needed to use the same views for registration and design didn't required any customisation so used that by just importing new form factory.
   * Frontend needed some logic with form elements and also optional fields are by default hidden and the best fit for that was post-render in RegistrationView.js
   * settings needed to be updated to make the required changes work.

***
## 2. ADG Testing pieline ([PR](https://github.com/OmnipreneurshipAcademy/edx-platform/pull/25)) ([LP-2431](https://philanthropyu.atlassian.net/browse/LP-2431))
1. Added new method `pytest_collection_modifyitems` in `edx-platform/conftest.py` from **line # 38 to 58**

**Reason:** This method is necessary to skip edx tests that are failing. This method cannot be created in any other file.

2. Updated `edx-platform/codecov.yml`

**Reason:** `codecov.yml` contains configuration for coverage reporting. Its configurations are updated as per ADG needs. This file cannot be moved to any other location.
***

## 3. Send all OTB emails using mandrill templates ([PR](https://github.com/OmnipreneurshipAcademy/edx-platform/pull/31)) ([LP-2418](https://philanthropyu.atlassian.net/browse/LP-2418))