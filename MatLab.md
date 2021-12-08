# Question 1

- This question involved making a visual representation on a graph in which the "location" points on the graph would correspond to the nearest "city" by colour coding.

- First step was to read in the files, in this case, they are parameters that are passed to the function as seen below:

```MATLAB
function out = drawchart(loca, city)
l = csvread(loca);
c = csvread(city, 0, 1);
end
```

- Next, I used the values that were read in from the CSV file and did a distance calculation based on my derived formula from the Pythagoreans theorem.

> After putting the input through the formulas, I put them all into an array and sorted them with their respected index. This can be seen in the code block below.

```MATLAB
function out = drawchart(loca, city)
l = csvread(loca);
c = csvread(city, 0, 1);
a = sqrt(sum(((l-c(1,:)).^2),2));
b = sqrt(sum(((l-c(2,:)).^2),2));
d = sqrt(sum(((l-c(3,:)).^2),2));
e = sqrt(sum(((l-c(4,:)).^2),2));
f = [a b d e];
[minval, minindex] = min(f,[],2);
```

- I then made the location data x and y values, along with making the city equal to the min index (which would correspond to the colour based on the index)

- All that was left to do after this was graph the locations x and y values along with their respected colours and the hold the graph and plot the cities.

```MATLAB
function out = drawchart(loca, city)
l = csvread(loca);
c = csvread(city, 0, 1);
a = sqrt(sum(((l-c(1,:)).^2),2));
b = sqrt(sum(((l-c(2,:)).^2),2));
d = sqrt(sum(((l-c(3,:)).^2),2));
e = sqrt(sum(((l-c(4,:)).^2),2));
f = [a b d e];
[minval, minindex] = min(f,[],2);
loc.x = l(:,1);
loc.y = l(:,2);
loc.city = minindex;
scatter(loc.x, loc.y, [], loc.city, 'filled')
hold on
scatter(c(:,1),c(:,2), 'r','o','filled')
hold off
end
```

# Question 2

- My first step from this question was making the base graph for the plots I was going to make. I realized that the x and y limits would have to differ for each graph, and each graph was read from a different CSV file. Therefore when making the function I made the filename and x and y limits to the graph parameters.

```MATLAB
function drawGraph(fileName,x,y)
data = csvread(fileName);
scatter(data(:,1),data(:,2));
ylim([x y]);
xlim([0 30]);
end
```

- Each curve is essentially the same but with a different set of values, so I will just be showing the code for the first curve and any successive curves can be assumed with their set of values.

> The comments will describe the steps taken

```MATLAB
hold on
%First Curve
f = fit(data(6:25,1),data(6:25,2),'poly2'); %using only the values of 6-25 for the plots to make the curve
plot(f,'--'); %plot a dashed line
x1 = data(1:5,1); % x values of unused points for the curves
y1 = data(1:5,2); % y vaLUES OF unused points for the graph
yf = f.p1*x1.^2 + f.p2*x + f.p3; % quadratic formula to find the actual value to compare too
error = sum(abs(yf-y1)); % calculating amount of error
```

- Note that each successive curve added to an error matrix that I was making to keep track of all of the calculated errors. `error = [error;sum(abs(yf-y1))];`

### Graph formatting and legend

- The following code is self-explanatory, it gives things like the title and legend proper names and colours for the curves.

> This also provides the output statements which I have done with the `fprintf` function

```MATLAB
title('Fitting Curves to Data From Given File');
xlabel('x');
ylabel('f(x) = y');
legend('Given Points','Curve 6-25','Curve 1-5 & 11-25','Curve 1-10 & 16-25','Curve 1-15 & 21-25','Curve 1-20','location','southeast');
hold off

line = ['Curve 6-25        ';'Curve 1-5 & 11-25 ';'Curve 1-10 & 16-25';'Curve 1-15 & 21-25';'Curve 1-20        '];
[m,i] = min(error);
fprintf("The minimum error is %8.3f for line %s for file %s\n\n", m,line(i,1:18),fileName);
```

## Question 3

The following algorithm used to approach the solution for this problem is a variant of the k Nearest Neighbour (kNN) algorithm.

- Using a random number generator I assigned the values into a matrix.

```MATLAB
a = readtable('iris.dat');

c.flower = categorical(a.Var5);
c.flower = renamecats(c.flower,{'Iris-setosa','Iris-versicolor','Iris-virginica'},{'1','2','3'});

%scatter(a.Var3,a.Var4,[],c.flower,'filled');

r = round(1 + rand(5,1)*149);
r = sort(r,1,'descend');

t = a(r(1),:);
for n = 2:5
    t = [t;a(r(n),:)];
end
```

- Next, I removed the unnecessary values from the file read in (Stored in the variable "a")

```MATLAB
for n = 1:5
    a([r(n)],:) = [];
end
```

- I then did the calculations and the nearest values to the random point given

```MATLAB
a.t1 = sqrt((t.Var3(1) - a.Var3).^2 + (t.Var4(1) - a.Var4).^2);
a.t2 = sqrt((t.Var3(2) - a.Var3).^2 + (t.Var4(2) - a.Var4).^2);
a.t3 = sqrt((t.Var3(3) - a.Var3).^2 + (t.Var4(3) - a.Var4).^2);
a.t4 = sqrt((t.Var3(4) - a.Var3).^2 + (t.Var4(4) - a.Var4).^2);
a.t5 = sqrt((t.Var3(5) - a.Var3).^2 + (t.Var4(5) - a.Var4).^2);
```

- The next step of my process is to loop through and check what iris type is the most common for that plotted point

```MATLAB
test = ['t1';'t2';'t3';'t4';'t5'];

cnt = 0;

for n = 1:5
    a = sortrows(a,test(n,1:2),'ascend');
    [s,~,j]=unique(a.Var5(1:5));
    fprintf("Test %d type is %s\n",n,t.Var5{n});
    fprintf("Most frequent nearest neighbour is %s\n",s{mode(j)});
    if strcmp(t.Var5{n},s{mode(j)}) == 0
        cnt = cnt + 1;
        fprintf("***** Mismatch *****\n");
    end
end
```

Next, I calculate the percent error for the points that were chosen and then print the results

```MATLAB
acc = ((5 - cnt)/5)*100;

fprintf("The accuracy is %8.2f%%\n",acc);
```

# Syntax

- Heavy use of the end command to match if, for, function, and other control statements makes for nesting to be very easy to understand

- Most math equations come just seem to work without imports or special ways, such as "^2" for exponent and abs() for absolute

- Uses 1 as the base index which can be confusing as no other language uses this for loops

- For loops that have a slightly different syntax than expected relies on the end command following syntax like

```MATLAB
for i = 0:5
end
```

Which outputs 0,1,2,3,4,5 so 6 values

- Can change the step value by setting a value in the middle of the range

```MATLAB
for i = 0:-1:5
end
```

Outputs 5,4,3,2,1,0

### plots

- Plots are built using the plot function

- Many different types of plots are supported

- Many plots can be combined into one using the `hold` command

# Under The Hood

- Matlab was originally designed to provide an interface to standard Linear Algebra libraries such as LINPACK/EISPACK. Today it's LAPACK. For other algorithms, they provide the references to which specific algorithm was used.

- Struct arrays and Cells are arrays of pointers pointing to objects in memory. These blocks may or may not be contiguous. Growing one of these still copies data, but only the pointer array. The pointed elements can end up anywhere.

- Functions are copied on write. There is no pass-by-reference, at all, and never will be (The person that gave the information to this was talking with one of the MATLAB engineers).

- An array is a contiguous block of memory. Resizing an array means allocating a completely new block of memory and copying the old over.

# Data Structures & Library

- MATrix LABoratory or commonly known as MATLAB is a proprietary multi-paradigm program language and a numeric computing environment. MATLAB has a good variety of data structures, especially with arrays and matrices.

- Matrices are mostly used by Matlab, A matrix is basically a 2-D array where the elements are arranged in rows and columns. Arrays are of 2 types and are described in the table. Structure array is a data type that groups related data using fields. Vector is a 1-D array of numbers.

- A block library is a collection of blocks that we can use from the built-in Simulink libraries. We can also make our own custom libraries for instances of blocks that we make. Matlab on its own has a large number of libraries which are called Add-On Toolboxes. Some examples are Curve Fitting Toolbox, Statistics & Machine Learning Toolbox and Mapping Toolbox

### Cell Array

-  An array that has cells that can store any data type. This can be incredibly useful when we want to store nontabular data and want to access the data using a numeric index.

### Multidimensional Array

- They are an extension of 2-D arrays as they have more than 2 dimensions

# Supported Paradigms

- MATLAB is a high-level multi-paradigm computing language used for data analysis and numeric computations.

- Since MATLAB is a computational language, it is meant to be used more procedural and functional. Recently MATLAB has branched into object-oriented programming.

- MATLAB supports object-oriented programming. Object-oriented programming allows for code to be organized into classes with their respective attributes. Each class may also contain methods, blocks of code containing operations to be performed, and events, blocks of code that send messages when something changes in the class.

- MATLAB focused originally more on procedural programming for numerical computations. Procedural programming executes code step by step to achieve the desired state. 

- MATLAB passes by value rather than by reference. This results in copies of values being made.

- MATLAB is a dynamically typed language, as well as being loosely typed. This allows for rapid prototyping but can cause problems when changing or reusing code

- MATLAB supports polymorphism but does not support overloading a function. Polymorphism is defining a function with an existing function name with different operations.

