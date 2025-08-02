Download Link: https://assignmentchef.com/product/SOLVED-Assignment-2-cmput-328

<p>You are going to implement a Convolutional Neural Network (CNN) (class Net) to classify the<br/>
CIFAR-10 dataset. The network architecture is not fixed. You will design the network architecture<br/>
yourself. You can check out this tutorial to get started.<br/>
However, there are some requirements that your network architecture must satisfy:<br/>
1. Your network architecture must have at least 4 layers (which is either a convolution or fully<br/>
connected layer passed into an activation function like Relu, Tanh, etc). Max pooling or strided<br/>
convolution layers used to downsample activation maps do not count. The number of layers<br/>
in your network will be very close to the number of activation functions.<br/>
2. Must have at least 1 convolution layer.<br/>
3. Must have at least 1 max pooling.<br/>
4. Must have at least 1 fully connected layer at the end<br/>
If your network architecture doesn’t satisfy any of the above requirements, marks will be<br/>
deducted. For every requirement that is not satisfied, you lose 10 points. Similar to Assignment<br/>
1, observe the metrics on the validation set to check for overfitting.</p><p>Implement a CNN model using a pretrained architecture (class PretrainedNet). Examples<br/>
include AlexNet, ResNet, etc. This Pytorch documentation might help you out. Save the weights<br/>
of the final fine-tuned model as best model.pth (CNN main.py does this for you). You will need<br/>
to submit this!<br/>
3 Additional Information<br/>
3.1 Template Code<br/>
You are given CNN main.py and CNN submission.py. Please do not make any changes to CNN main.py<br/>
as you will not be submitting this file. CNN submission.py has some template code provided. You<br/>
are free to make changes to the functions/classes and add your own, but make sure they return what<br/>
CNN main.py is expecting.<br/>
You are free to define your own training/validation splits and transforms in the function<br/>
load dataset(pretrain). Some default template code has been provided, that you can modify if<br/>
you wish to do so. If you need to define your own transformations for the test test, you can pass it<br/>
to the main file by editing the variable test transform. You can use the variable pretrain if you<br/>
want to define something different for part 2.<br/>
1<br/>
3.2 Running the Code<br/>
If you have paramparse installed, you can use command line arguments.<br/>
1. Part 1: python3 CNN main.py<br/>
2. Part 2: python3 CNN main.py pretrained=1<br/>
or<br/>
python3 CNN main.py pretrained=1 load model=1<br/>
if you want to load the saved checkpoint instead. The runtime displayed when load model=1<br/>
is the time taken for test set inference. (This is how we’ll run your submission for this part<br/>
while grading!)<br/>
3.3 Grading<br/>
Please keep in mind that there are no partial marks in this assignment. Your code will not be<br/>
debugged while grading. Any submission that fails to run or does not fall above the Accuracy<br/>
lower-bound will get no marks. Exceeding Runtimes will result in penalties. All runtimes are<br/>
with respect to Colab GPU.<br/>
Runtime penalty: If you exceed the runtime threshold by 10*k%, you will be penalized k%. For<br/>
example, if you exceeded the runtime by 20%, the incurred penalty will be 2%.<br/>
3.3.1 Part 1<br/>
1. Accuracy: should be minimum 65% to get the maximum score. Score will scale linearly from<br/>
55-65% on the test set. Any submission with a test accuracy &lt; 55% will get no marks.<br/>
2. Runtime: Should be less than 300 seconds.<br/>
3.3.2 Part 2<br/>
1. Accuracy: should be minimum 90% to get the maximum score. Score will scale linearly from<br/>
80-90% on the test set. Any submission with a test accuracy &lt; 80% will get no marks.<br/>
2. Runtime (inference on test set only): Should be less than 150 seconds<br/>
3.4 Submission Guidelines<br/>
Zip CNN submission.py and best model.pth into Assignment2.zip. If you unzip the file, your folder<br/>
structure should look like:<br/>
Assignment2<br/>
CNN submission.py<br/>
best model.pth<br/>
Do not submit CNN main.py .<br/>
3.5 Collaboration Policy<br/>
This must be your own work. Do not share or look at the code of other students (whether they are<br/>
inside or outside the class). You can talk to others in the class about solution ideas (but detailed<br/>
enough that you are verbally sharing, hearing or seeing the code). You must cite online resources<br/>
that were referred to and to whom you talked with, in the comments of your programs.<br/>
Chatgpt is allowed. However, we reserve the right to evaluate any student’s submission further<br/>
through a viva, if we have reason to believe that they do not understand the solution that they have<br/>
submitted.</p>

Contact Email: Contact@assignmentchef.com