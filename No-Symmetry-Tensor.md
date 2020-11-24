No-Symmetry Tensor is a tensor without any symmetry, which is just a normal tensor. For example use
```c++
using Tensor = TAT::Tensor<double, TAT::NoSymmetry>;
```
then `Tensor` is a no-symmetry tensor with basic scalar type as `double`

# Create tensor
To create a no-symmetry tensor, pass names and dimension for each dimension of tensor
```c++
auto tensor1 = TAT::Tensor<double, TAT::NoSymmetry>({"A", "B"}, {3, 4});
std::cout << tensor1 << "\n";
```
The result is something like
```
{names:[A,B],edges:[3,4],blocks:[6.91832e-310,4.66918e-310,3.16202e-322,3.95253e-322,4.66986e-310,0,3.39519e-313,5.76075e+180,4.1237e+97,2.69151e+276,1.39981e+93,1.19745e+16]}
```
Please notice that the tensor content is not initialized yet, to initialize it with all zero, use
```c++
auto tensor1 = TAT::Tensor<double, TAT::NoSymmetry>({"A", "B"}, {3, 4}).zero();
std::cout << tensor1 << "\n";
```
And get
```
{names:[A,B],edges:[3,4],blocks:[0,0,0,0,0,0,0,0,0,0,0,0]}
```
When you pass names information and dimension information, You cannot pass type `std::vector<std::string>` or `std::vector<int>`, unless you define macro `TAT_USE_EASY_CONVERSION` before include `TAT/TAT.hpp`. if this macro not defined, the argument type is `std::vector<TAT::FastName>` and `std::vector<TAT::Edge<TAT::NoSymmetry>>`.

# Initialize tensor

## Initialize data for test
you can easily initialize data for some simple test by `tensor1.test()`, which will initialize data as natural number sequence.