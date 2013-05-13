# Using jsUnity and node-jscoverage

 <a href="JSModuleActions">prev</a> | <a href="RefManual">home</a> | <a href="RefManualArangoErrors">next</a> 
<ul><li><a href="jsUnity">Using jsUnity and node-jscoverage</a>
<ul><li><a href="jsUnity#wiki-1jsUnityIntro">jsUnity</a></li>
<li><a href="jsUnity#wiki-1jsUnityRunningTest">Running jsUnity Tests</a></li>
<li><a href="jsUnity#wiki-1jsUnityRunningCoverage">Running jsUnity Tests with Coverage</a> </li>
</ul>
</li>
</ul>


  

<a name="1jsUnityIntro"></a>

## jsUnity

The ArangoDB contains a wrapper for <a href="http://jsunity.com/">jsUnity</a>, a lightyweight universal JavAScript unit testing framework.

<a name="1jsUnityRunningTest"></a>

## Running jsUnity Tests

Assume that you have a test file containing 

    function aqlTestSuite () {
      return {
        testSizeOfTestCollection : function () {
          assertEqual(5, 5);
      };
    }
    
    jsUnity.run(aqlTestSuite);
    
    return jsunity.done();


Then you can run the test suite using  <tt>jsunity.runTest</tt> 

    unix> ju.runTest("test.js");
    2012-01-28T19:10:23Z [10671] INFO Running aqlTestSuite
    2012-01-28T19:10:23Z [10671] INFO 1 test found
    2012-01-28T19:10:23Z [10671] INFO [PASSED] testSizeOfTestCollection
    2012-01-28T19:10:23Z [10671] INFO 1 test passed
    2012-01-28T19:10:23Z [10671] INFO 0 tests failed
    2012-01-28T19:10:23Z [10671] INFO 1 millisecond elapsed


<a name="1jsUnityRunningCoverage"></a>

## Running jsUnity Tests with Coverage

You can use the coverage tool <a href="https://github.com/visionmedia/node-jscoverage"><tt>node-jscoverage</tt></a>.

Assume that your file live in a directory called <tt>lib</tt>. Use 

    node-jscoverage lib lib-cov


to create a copy of the JavaScript files with coverage information. Start the ArangoDB with these files and use  <tt>jsunity.runCoverage</tt> instead of  <tt>jsunity.runTest</tt>. 


