This page is meant to explain the Hoare triples page so that future members of this project can understand the code. You need to know Dafny to fully comprehend the concepts talked about in this page.

On the Hoare Triples page, when the "Verify Triple" button is clicked, the code is parsed into Dafny and run. If the code gives a response then that output will be shown, otherwise there will be an error message explaining what is wrong with the code from the Dafny perspective.

For parsing the Dafny file, the given code is split into an array of three elements, the precondition, (middle) code, and postcondition. The precondition and postcondition are stored in variables. Next, we convert the variables present in the precondition into the correct syntax. After that we go through the method body and postcondition to ensure that variables are defined and then we convert the postcondition into the correct syntax. Then we add the "requires" and "ensures" keywords with the appropriate precondition and postcondition respectively.

Then, we initialize the postcondition variables to the precondition variables. After that we add all of the (middle) code is added with there being checks for certain syntax which would need to be converted into Dafny, such as "=" should be ":". Once all of that code is added, we add the ending curly brace and return all of the code in Dafny formatting.

A post request is then made with the Dafny code. If the code gets a response then that will be displayed and if there is some sort of error that will be displayed in the console.