Welcome to the cchaid wiki!



### **To install from R prompt:**

    install.packages("devtools")
    devtools::install_github("username/packagename")



### **Prepare Dataset:**

Your raw dataset should look like below ([or like here](https://github.com/sriramab/projectimages/blob/master/cchaid_dataset.jpg)), and the use the function `cc_define_file("aidwork3.txt")` to read in your daw data 

Note1:  First row indicating whether the column in nominal(n), ordinal(o), do_not_consider(x), continuous(c)

Note2: Second row containing the names of the columns should be plain text without any special symbols, no dashes, no hyphens.

![Snapshot of Raw Dataset](https://github.com/sriramab/projectimages/blob/master/cchaid_dataset.jpg)