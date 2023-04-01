## Unittests

Django’s unit tests use a Python standard library module: [unittest](https://docs.python.org/3/library/unittest.html#module-unittest).

1. The folder structure of testcases looks like the following:
   ```
   demo
   └── tests
       ├── __init__.py         # for discovery
       ├── component1
       │   ├── __init__.py     # for discovery
       │   ├── test_case2.py
       │   └── test_case3.py
       └──test_case1.py
   ```

2. To write a Testcase just use `django.test.TestCase`:
   ```
   from django.test import TestCase
   
   class NewTestCase(TestCase):
   ```

2. Make sure you are in the same directory as the `manage.py` file.


3. To execute **just** the method `method1()` in the test located in `backend/demo/tests/component1/test1.py`, type:
   ```
   python3 manage.py test demo.tests.component1.test_case1.method1
   ```

4. To execute **just** the test located in `backend/demo/tests/component1/test1.py`, type:
   ```
   python3 manage.py test demo.tests.component1.test_case1
   ```

5. To execute **all** tests located beyond `backend/demo/tests/component1/*`, type:
   ```
   python3 manage.py test demo.tests.component1
   ```

6. To execute **all** tests type:
   ```
   python3 manage.py test
   ```