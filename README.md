PART A 
01.Rprogram to illustrate with if-else statement and how does it operate on vectors of varaiable length 
num = c() 
print("enter values for numeric vector(end with 0") 
repeat{ 
a = (readline("Enter numbers:")) 
if (is.na(a)){ 
next 
} 
if (a == 0){ 
break 
} 
num = c(num,a) 
} 
even = ifelse(test = num %% 2 == 0, yes = num, no = NA ) 
odd  = ifelse(test = num %% 2 != 0, yes = num, no = NA ) 
print("original list:") 
print(num) 
print("Even numbers in the list:") 
print(even) 
print("odd numbers in the list:") 
print(odd) 


02.Program illustrate with for loop and stop on condition, to print the error message 
Sum <- 0 
for (i in 1:10) { 
n <- as.numeric(readline("enter any number: ")) 
if (n == -999) { 
stop(cat("Sentinel value -999 detected. Stopping program. The sum is:", 
Sum)) 
} 
Sum <- Sum + n 
} 
cat("The sum is:", Sum, "\n") 


3.Prgm of Anova
set.seed(42)
data=data.frame(
  Group=factor(rep(c("Contol","TreatA","TreatB"),each=20)),
  score=c(
    rnorm(20,mean=50,sd=5),
    rnorm(20,mean=55,sd=5),
    rnorm(20,mean=62,sd=5))
)
cat("Anova result")
anova<-aov(score~Group,data=data)
summary(anova)
cat("Pairwise t test")
pairwise.t.test(
  x=data$score,
  g=data$Group,
  p.adjust.methods="bonferroni"
)
cat("tukey hsd comparison")
TukeyHSD(anova)

04.# Program Compute mean values for vector aggregates defined by 
factors tapply and sapply 
numeric_vector <- c(12, 15, 18, 22, 25, 28, 32, 35, 38) 
factor_vector  <- factor(c("Low", "Low", "Low", "Med", "Med", "Med", "High", "High", "High")) 
mean_by_tapply <- tapply(numeric_vector, factor_vector, mean) 
cat("--- tapply() Output ---\n") 
print(mean_by_tapply) 
groups_list <- split(numeric_vector, factor_vector) 
mean_by_sapply_list <- sapply(groups_list, mean) 
cat("\n--- sapply() on split groups ---\n") 
print(mean_by_sapply_list) 
dataset 
data_matrix <- data.frame( 
Group_A = c(10, 20, 30), 
Group_B = c(40, 50, 60), 
Group_C = c(70, 80, 90) 
) 
mean_by_sapply_df <- sapply(data_matrix, mean) 
cat("\n--- sapply() across columns ---\n") 
print(mean_by_sapply_df) 


05# R Program to implement different String Manipulation Functions  
str1 <- "Rani" 
str2 <- "Channamma" 
str3 <- "University" 
# 1. String Concatenation 
cat("--- 1. CONCATENATION ---\n") 
print(paste(str1, str2, str3)) 
print(paste(str1, str2, str3, sep = "-")) 
print(paste0(str1, str2, str3)) 
# 2. String Length 
cat("\n--- 2. STRING LENGTH ---\n") 
txt <- "R Programming" 
print(nchar(txt)) 
# 3. Case Conversion 
cat("\n--- 3. CASE CONVERSION ---\n") 
sample_text <- "RCU Belagavi" 
print(toupper(sample_text)) 
print(tolower(sample_text)) 
# 4. Substring Extraction and Modification 
cat("\n--- 4. SUBSTRING ---\n") 
word <- "Programming" 
print(substr(word, 1, 7)) 
mod_text <- "Hello R World" 
substr(mod_text, 1, 5) <- "Great" 
print(mod_text) 
# 6. String Trimming (trimws) 
cat("\n--- 6. STRING TRIMMING ---\n") 
padded_text <- "   Hello RCU Belagavi   " 
print(trimws(padded_text))         
  # Both sides 
print(trimws(padded_text, "left"))   # Left side only 
print(trimws(padded_text, "right"))  # Right side only 
# 7. Prefix and Suffix Checks 
cat("\n--- 7. STARTS/ENDS WITH ---\n") 
str_check <- "RCU_BCA_DataScience" 
print(startsWith(str_check, "RCU")) 
print(endsWith(str_check, "DataScience")) 
# 8. String Repetition 
cat("\n--- 8. STRING REPETITION ---\n") 
print(strrep("RCU ", 3)) 
# 9. String Splitting 
cat("\n--- 9. STRING SPLIT ---\n") 
csv_data <- "Data Science,Machine Learning,R Analytics" 
print(strsplit(csv_data, ",")[[1]]) 
# 10. Pattern Matching 
cat("\n--- 10. PATTERN MATCHING ---\n") 
courses <- c("R Programming", "Python", "Database", "R Analytics") 
print(grep("R", courses)) 
print(grepl("R", courses)) 
# 11. String Formatting & Raw Conversion 
cat("\n--- 11. FORMATTING & RAW CONVERSION ---\n") 
name <- "Rahul" 
score <- 88.456 
cat(sprintf("Student %s scored %.2f%%\n", name, score)) 
print(charToRaw("RCU")) 


06.# R Program illustrate Reading and Writing Files 
employee_data <- data.frame( 
ID = c(101, 102, 103, 104), 
Name = c("Alice", "Bob", "Charlie", "David"), 
Department = c("HR", "IT", "Finance", "IT"), 
Salary = c(55000, 72000, 68000, 80000), 
stringsAsFactors = FALSE 
) 
write.csv(employee_data, file = "employees.csv", row.names = FALSE) 
cat("CSV file created successfully.\n\n") 
read_csv_data <- read.csv("employees.csv") 
cat("--- Contents of employees.csv ---\n") 
print(read_csv_data) 
cat("\n") 
new_employee <- data.frame(ID = 105, Name = "Eve", Department = "HR", 
Salary = 61000) 
write.table(new_employee, file = "employees.csv", append = TRUE,  
sep = ",", col.names = FALSE, row.names = FALSE) 
updated_csv <- read.csv("employees.csv") 
cat("--- Updated CSV after appending --- \n") 
print(updated_csv) 
cat("\n") 
lines_to_write <- c( 
"R File Handling Example", 
"Line 1: Learning how to write text.", 
"Line 2: Learning how to read text." 
) 
writeLines(lines_to_write, con = "sample.txt") 
cat("Text file created successfully.\n\n") 
file_connection <- file("sample.txt", "r") 
text_data <- readLines(file_connection) 
close(file_connection)  # Always close connections 
cat("--- Contents of sample.txt ---\n") 
print(text_data) 



07.R program for any visual representation of an object with Creating graphs using graphic functions also demonstrate the legends: plot(),hist(),linechart(),pie(),boxplot(),scatterplot().. 
set.seed(42) 
months     <- c("Jan", "Feb", "Mar", "Apr", "May", "Jun") 
sales      
<- c(12, 18, 15, 25, 21, 30) 
expenses   <- c(8, 12, 10, 15, 14, 18) 
categories <- factor(rep(c("Type A", "Type B"), each = 25)) 
values     <- c(rnorm(25, mean = 50, sd = 5), rnorm(25, mean = 60, sd = 8)) 
# Set layout grid (2 rows, 3 columns) to view all plots together 
par(mfrow = c(2, 3), mar = c(4, 4, 3, 1)) 
# 1. Line Plot (Linechart) 
plot(1:6, sales, type = "o", col = "darkblue", pch = 16, lwd = 2, 
xlab = "Month Index", ylab = "Amount ($k)", main = "1. Line Chart", 
xaxt = "n") 
axis(1, at = 1:6, labels = months) 
lines(1:6, expenses, type = "o", col = "red", pch = 17, lwd = 2) 
# Legend for Line Chart 
legend("topleft", legend = c("Sales", "Expenses"), 
col = c("darkblue", "red"), pch = c(16, 17), lty = 1, bty = "n") 
# 2. Histogram 
hist(values, col = "skyblue", border = "white", 
xlab = "Values", main = "2. Histogram", breaks = 8) 
# Legend for Histogram 
legend("topright", legend = c("Value Distribution"), 
fill = "skyblue", border = "white", bty = "n") 
# 3. Pie Chart 
pie_data   <- c(40, 25, 20, 15) 
pie_labels <- c("Product A", "Product B", "Product C", "Product D") 
pie_colors <- c("#1B9E77", "#D95F02", "#7570B3", "#E7298A") 
pie(pie_data, labels = paste0(pie_data, "%"), col = pie_colors, 
main = "3. Pie Chart") 
# Legend for Pie Chart 
legend("bottomleft", legend = pie_labels, fill = pie_colors, 
cex = 0.8, bty = "n") 
# 4. Boxplot 
boxplot(values ~ categories, col = c("lightgreen", "orange"), 
xlab = "Category", ylab = "Values", main = "4. Boxplot") 
# Legend for Boxplot 
legend("topleft", legend = c("Type A", "Type B"), 
fill = c("lightgreen", "orange"), bty = "n") 
http://127.0.0.1:15570/graphics/0960ce11-4af1-4069-aa40
59274c46efea.png 
# 5. Scatter Plot 
heights <- rnorm(50, mean = 170, sd = 10) 
weights <- heights * 0.4 + rnorm(50, mean = 0, sd = 3) 
gender  <- factor(rep(c("Male", "Female"), each = 25)) 
plot(heights, weights, col = ifelse(gender == "Male", "blue", "magenta"), 
pch = ifelse(gender == "Male", 16, 17), 
xlab = "Height (cm)", ylab = "Weight (kg)", main = "5. Scatter Plot") 
# Legend for Scatter Plot 
legend("bottomright", legend = c("Male", "Female"), 
col = c("blue", "magenta"), pch = c(16, 17), bty = "n") 
# 6. Generic Plot Function (plot) 
x_val <- seq(-3, 3, length.out = 100) 
y_sin <- sin(x_val) 
y_cos <- cos(x_val) 
plot(x_val, y_sin, type = "l", col = "darkgreen", lwd = 2, 
xlab = "x", ylab = "f(x)", main = "6. Generic Plot Function") 
lines(x_val, y_cos, col = "purple", lwd = 2, lty = 2) 
# Legend for Generic Plot Function 
legend("topleft", legend = c("sin(x)", "cos(x)"), 
col = c("darkgreen", "purple"), lty = c(1, 2), lwd = 2, bty = "n") 
# Reset layout parameters back to default 
par(mfrow = c(1, 1)) 



PART B 
01. R PROGRAM FOR WITH ANY DATASET CONTAINING DATA FRAME 
OBJECT AND EMPLOY MANIPULATING AND ANALYZING DATA 
student <- data.frame( 
Name = c("Asha", "Rahul", "Priya", "Amit", "Sneha"), 
Age = c(20, 21, 19, 22, 20), 
Marks = c(85, 72, 90, 65, 78) 
) 
print(student) 
str(student) 
summary(student) 
high_marks <- subset(student, Marks > 75) 
print(high_marks) 
student$Result <- ifelse(student$Marks >= 40, "Pass", "Fail") 
print(student) 
print(mean(student$Marks)) 
print(median(student$Marks)) 
print(sd(student$Marks)) 
print(max(student$Marks)) 
print(min(student$Marks)) 
student <- student[order(student$Marks, decreasing = TRUE), ] 
print(student) 
barplot(student$Marks, 
names.arg = student$Name, 
main = "Student Marks", 
xlab = "Students", 
ylab = "Marks", 
col = "skyblue")


02. # PROGRAM TO CREATE AN APPLICATION OF LINEAR REGRESSION IN MULTIVARIATE CONTEXT FOR PREDICTIVE PURPOSE 
data <- data.frame( 
Experience = c(1,2,3,4,5,6,7,8,9,10), 
Education = c(12,12,13,13,14,14,15,15,16,16), 
Age = c(22,24,25,27,29,31,33,35,37,40), 
Salary = c(20000,22000,25000,28000,32000, 
35000,39000,43000,47000,52000) 
) 
print(data) 
train <- data[1:8, ] 
test <- data[9:10, ] 
model <- lm(Salary ~ Experience + Education + Age, 
data = train) 
print(model) 
summary(model) 
predicted <- predict(model, test) 
print(predicted) 
result <- data.frame( 
Actual = test$Salary, 
) 
Predicted = predicted 
print(result) 
mse <- mean((test$Salary - predicted)^2) 
cat("Mean Squared Error =", mse, "\n") 


03. #FIND MEAN, MEDIAN,VARIANCE AND SD 
marks <- c(10, 20, 20, 30, 40, 20, 50) 
mean_marks <- mean(marks) 
print(mean_marks) 
median_marks <- median(marks) 
print(median_marks) 
mode_marks <-as.numeric(sort(marks), decreasing = TRUE)[1] 
print(mode_marks) 
variance_marks <- var(marks) 
print(variance_marks) 
sd_marks <- sd(marks) 
print(sd_marks)

4.Pgm that perform data cleaning and transformation
data <- data.frame(
  ID = c(1, 2, 3, 3, 4),
  Name = c("Amit", "Riya", "Rahul", "Rahul", NA),
  Marks = c(80, NA, 75, 75, 90),
  Age = c(20, 21, 19, 19, 22)
)
print(data)
data$Name[is.na(data$Name)] <- "Unknown"
data$Marks[is.na(data$Marks)] <- mean(data$Marks, na.rm = TRUE)
data <- unique(data)
names(data)[names(data) == "Name"] <- "Student_Name"
data$Result <- ifelse(data$Marks >= 40, "Pass", "Fail")
filtered_data <- data[data$Marks > 75, ]
sorted_data <- filtered_data[order(filtered_data$Marks, decreasing = TRUE), ]
cat("Final Cleaned Data:\n")
print(data)
cat("Filtered and Sorted Data:\n")
print(sorted_data)


5.Employee Data Analysis Using CSV
emp <- read.csv("input.csv")
print(emp)
cat("Total Rows:", nrow(emp), "\n")
cat("Total Columns:", ncol(emp), "\n")
max_salary <- max(emp$Salary)
cat("Maximum Salary:", max_salary, "\n")
max_emp <- emp[emp$Salary == max_salary, ]
print(max_emp)
it_emp <- emp[emp$Department == "IT", ]
print(it_emp)
it_high <- emp[emp$Department == "IT" & emp$Salary > 20000, ]
print(it_high)
write.csv(it_high, "output.csv", row.names = FALSE)
cat("Details saved in output.csv successfully\n")

6.Transpose pgm
A <- matrix(c(10, 20, 30, 40, 50, 60, 70, 80, 90),nrow=3,ncol =3)
print(A)
print(t(A))
print(rowSums(A))
print(colSums(A))
print(which(A == min(A), arr.ind = TRUE))
print(which(A == max(A), arr.ind = TRUE))
print(sum(diag(A)))


7.ItemDataFrame,SubsettingandMerging(Part B–Question7)
item <- data.frame(
itemCode = c(1001, 1002, 1003, 1004, 1005),
itemCategory = c("Electronics", "Desktop Supplies",
"Office Supplies", "USB", "CD Drive"),
itemPrice = c(700, 300, 350, 400, 800)
)
print(item)
#a)Display items with price >= 350
print(subset(item, itemPrice >= 350))
#b)Display Office Supplies or Desktop Supplies
print(subset(item, itemCategory %in%
c("Office Supplies", "Desktop Supplies")))
#c)Create another data frame
item_details <- data.frame(
itemCode = c(1001, 1002, 1003, 1004, 1005),
  ItemQtyonHand = c(10, 20, 15, 12, 8),
  ItemReorderLvl = c(5, 10, 5, 6, 4)
)
print(item_details)
#Mergebothdataframes
result <- merge(item, item_details, by = "itemCode")
print(result)
