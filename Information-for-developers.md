# 8. Information for developers

For the moment, all the source code of the project is written mainly in 
a single file named **mdgpu_np.cu** with its corresponding header file named 
**mdgpu_np.cuh** located in the **src** directory. This decision was taken for the 
sake of simplicity given that the whole project size is relatively small. 
In the future, this approach could be improved with a much more elegant 
solution, by separating the main source code into smaller modules.
