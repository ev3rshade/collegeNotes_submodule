＜input file＞
example：[file name] sample00.stg

          8 # the total number of tasks（except dummy tasks）
          0          0          0
          1          1          1          0
          2          3          1          0
          3          3          1          1
          4          2          1          1
          5          6          2          3          4
          6          7          2          3          4
          7          4          2          5          6
          8          5          1          2
          9          0          2          7          8


input file 1st line: the total number of tasks
After the 2nd line, it indicates the information of individual tasks 
1 row：Task number
2 row：Task cost
3 row：number of predecessor tasks
after 4 row：predecessor task number


attention:
-The task numbers are not always lined up in order from input to output 0 to 9.


＜program specification＞
input specification：
The task graph input by input_data() is stored in the array of structure "_task" defined in support.h.

struct _task
{
    int no;          /*task number*/ 
    int cost;        /*task cost*/
    int total_pre;   /*number of predecessor tasks*/
    int *pre;        /*predecessor task number*/
} *task;

The result of array task when sample.stg is read by input_data () is shown.
**  example of _task structure  (input data： sample00.stg) **

	task[0].no = 0;
	task[0].cost = 0;
	task[0].total_pre = 0;
	task[0].pre = NULL;

	task[1].no = 1;
	task[1].cost = 1;
	task[1].total_pre = 1;
	task[1].pre[0] = 0;

	task[2].no = 2;
	task[2].cost = 3;
	task[2].total_pre = 1;
	task[2].pre[0] = 1;

  	task[3].no = 3;
	task[3].cost = 3;
	task[3].total_pre = 1;
	task[3].pre[0] = 1;

  	task[4].no = 4;
	task[4].cost = 2;
	task[4].total_pre = 1;
	task[4].pre[0] = 1;

  	task[5].no = 5;
	task[5].cost = 6;
	task[5].total_pre = 2;
	task[5].pre[0] = 3;
	task[5].pre[1] = 4;

  	task[6].no = 6;
	task[6].cost = 7;
	task[6].total_pre = 2;
	task[6].pre[0] = 3;
	task[6].pre[1] = 4;

  	task[7].no = 7;
	task[7].cost = 4;
	task[7].total_pre = 2;
	task[7].pre[0] = 5;
	task[7].pre[1] = 6;

  	task[8].no = 8;
	task[8].cost = 5;
	task[8].total_pre = 1;
	task[8].pre[0] = 2;

  	task[9].no = 9;
	task[9].cost = 0;
	task[9].total_pre = 2;
	task[9].pre[0] = 7;
	task[9].pre[1] = 8;


Since data is input like this, create a scheduler by referring to these values.


＜output specification＞
Global variable "total_cost" defined in support.c and structure "_pe" are used for output.

struct _pe
{
    int *task_no;
    int *task_cost;
} *pe;

total_cost : time of last execution 

structure _pe:
task_no is the number of assigned task
task_cost is the cost of assigned task

Structure _pe is prepared for the total number of tasks(total_pe).
The subscript of pe indicates the number of the processor, and the subscripts of task_no and task_cost indicate the number of the task assigned to the processor.

To assign task number 2 and task number 4 to  PE1(processor 1), 

	pe[1].task_no[0] = 2;
	pe[1].task_cost[0] = 3;

	pe[1].task_no[1] = 4;
	pe[1].task_cost[1] = 2;

express like this.


When task is not assigned to PE(status : IDLE), task number is "-1".
Also, store the time of IDLE in task_cost.

When task number 3 is assigned to PE1 first and then 1 unit time becomes IDLE,

	pe[1].task_no[0] = 3;
	pe[1].task_cost[0] = 3;

	pe[1].task_no[1] = -1;
	pe[1].task_cost[1] = 1;

express like this.

attention：
・Ingress node and egress node (task numbers 0 and 9 in sample) are dummy tasks and must not be expressed in output variable "out".


For reference, the output result of sample00.stg is shown for sample00.gnt.
**  example of structure out  (output data： sample00.gnt) **

	total_cost = 16;

	pe[0].task_no[0] = 1;
	pe[0].task_cost[0] = 1;

	pe[0].task_no[1] = 3;
	pe[0].task_cost[1] = 3;

	pe[0].task_no[2] = -1;
	pe[0].task_cost[2] = 1;

	pe[0].task_no[3] = 6;
	pe[0].task_cost[3] = 7;

	pe[0].task_no[4] = 7;
	pe[0].task_cost[4] = 4;

	pe[1].task_no[0] = 2;
	pe[1].task_cost[0] = 3;

	pe[1].task_no[1] = 4;
	pe[1].task_cost[1] = 2;

	pe[1].task_no[2] = 5;
	pe[1].task_cost[2] = 6;

	pe[1].task_no[3] = 8;
	pe[1].task_cost[3] = 5;

＜output file＞
The value stored in the structure out is output to a file by the output function.

Enter * .gnt for the output file name.
An example of the output file is shown below.

2              # the number of pe
1              # No data transfer sign
PE 1
PE 2
16             #total_cost
      1      1 #pe[0].task_no[0]、pe[0].task_cost[0]
      3      3 #pe[0].task_no[1]、pe[0].task_cost[1]
      0      1 #Outputs at zero cost when not working(IDLE)
      6      7
      7      4
      2      3 #pe[1].task_no[1]、pe[0].task_cost[1]
      4      2
      5      6
      8      5
"16"           #total_cost