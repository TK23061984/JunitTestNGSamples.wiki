@Test: The Test annotation tells JUnit that the public void method to which it is attached can be run as a test case. To run the method, JUnit first constructs a fresh instance of the class then invokes the annotated method. Any exceptions thrown by the test will be reported by JUnit as a failure. If no exceptions are thrown, the test is assumed to have succeeded.

public class MyTestClass {
    @Test
    public void myTestMethod() {
        /**
         * Use Assert methods to call your methods to be tested.
         * A simple test to check whether the given list is empty or not. 
         */
       org.junit.Assert.assertTrue( new ArrayList().isEmpty() );
    }
 }
@Test (expected = Exception.class): Sometimes we need to test the exception to be thrown by the test. @Test annotation provides a parameter called 'expected', declares that a test method should throw an exception. If it doesn't throw an exception or if it throws a different exception than the one declared, the test fails.

- See more at: http://java2novice.com/junit-examples/junit-annotations/#sthash.rcGeyFXT.dpuf