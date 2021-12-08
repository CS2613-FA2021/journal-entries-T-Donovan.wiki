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

## Question 2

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

