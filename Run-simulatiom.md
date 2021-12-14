# Initial Helloworld Simulation
## create helloworld file
In this section we are going to build mannix helloworld aplication. A program that print a matrix.<br>
From mannix root folder, go to software->risk_simul->source. this will be the simulation environment directory.<br>
## include files
First include the file
**<br> '#include "../include/cnn_inc.h"'. <br>**
This file contains:
* **Standard libreries** (only in **github** environment).
* **enics libraries** (only in **gitlab** environment) 
* **'../config/man_def.h'** - configuration file, more details in the next section.
* **'man_struct.h'**        - mannix structures header file, more details in the next section.
* **'read_csv.h'**          - in use when the user read input data and parameters from csv files, more details in the next section.
* **'mannixlib.h'**         - memory allocation. mannix program allocate data in runtime, more details in the next section.
* **'mannix_matrix.h', 'mannix_tensor.h', 'mannix_4dtensor.h'** - mannix structures operation file, more details in the next section. 
* **'mannix_accelerator'** - accelerator lib. (only in **gitlab** environment)

## initial setup - memory allocation and management
create main function:
**<br> 'int main() {' <br>**
Inside the main function add 
**<br>'#include "../include/tensor_allocation_setup.h"' <br>**
which is the memory management setup file.
This file contains two parts: 
1. bytes arrays - the memory needed for the program.
2. Allocators - a struct for the bytes arrays management. The allocator return pointer for the next free memory in the bytes arrays or error if it out of space.
## Create mannix struct 
The simplest struct in the mannix lib is mannix matrix. <br>
we can choose one of the follow:
1. Matrix_int8 - number between -128 to 127.
2. Matrix_uint8 - number between 0 to 255.
3. Matrix_int32 - integer number.

We first define our struct:
**<br>'Matrix_int8 fc_weight[1];'<br>**
Next we define the matrix size (width and height) and allocate memory (with the allocator we define before):
<br>**'creatMatrix_int8(3, 4,  &fc_weight[2],   (Allocator_int8*)  al);'<br>**
This matrix contains 3 rows and 4 columns.
## Fill the matrix with data
we can load data to the matrix by two ways:
1. read the data from csv file.
2. read the data from database file (text file).
we will first focus in the first method. <br>
Before doing so, lets create csv file. For this example it will look like that: <br>
---- matrix.csv ----- <br>
1, 2, 3 <br>
4, 5, 6 <br>
7, 8, 9 <br>
10, 11, 12 <br>
--------------------- <br>

