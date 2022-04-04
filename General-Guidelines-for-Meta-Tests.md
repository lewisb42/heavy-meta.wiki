For a given student's unit test method, consider the following meta-tests:
* test for existence of @Test
* test for existence of Arrange, Act, Assert stages
* test non-existence of invalid method calls (e.g., adding a list element when the test is for empty list)

Try to be as atomic as possible with meta-tests. For example, don't have a test that both tests for failure of the student's test when a list is empty AND tests that the student attempted to add something to the list.
