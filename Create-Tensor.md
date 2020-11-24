To create a tensor without symmetry which basic scalar type is `double`, use
```c++
auto tensor1 = TAT::Tensor<double, TAT::NoSymmetry>({"A", "B"}, {3, 4});
std::cout << tensor1 << "\n";
```
Result is something like
```
{names:[A,B],edges:[3,4],blocks:[6.91832e-310,4.66918e-310,3.16202e-322,3.95253e-322,4.66986e-310,0,3.39519e-313,5.76075e+180,4.1237e+97,2.69151e+276,1.39981e+93,1.19745e+16]}
```
Please notice that the tensor content is not initialized yet