# Transfer Functions
The transfer function in a Neuron may be a linear or a nonlinear function of net input. A particular transfer function is chosen to satisfy some specification of the problem that the neuron is attempting to solve. For more details refer to [Transfer Functions](https://mlnotebook.github.io/post/transfer-functions/).

Below is a brief introduction to the implemented transfer functions in this repo and an icon for the transfer function is shown in figures.

## Hard Limit Transfer Function:
<p align="center"><img src="https://lh3.googleusercontent.com/proxy/p2KpTj13DlmmfmJLC_h0oA4sIz-bkGG3ewDKKoRirNo41bxku2bktQGoLn22bb7p-Z5WH4NCLpK0ivkHxvtOL1cc-_3U_MJXRwAUFuX9" alt="hardlim(n)" /></p>

The hard limit transfer function sets the output of the neuron to 0 if the function argument is less than 0, or 1 if
its argument is greater than or equal to 0. This function is used to create neurons that classify inputs into two distinct categories.

## Linear Transfer Function:
<p align="center"><img src="https://lh3.googleusercontent.com/proxy/ODcLu3aMVvVfX0nqCCrtlNBE-_s988EZSiSZ8y9tH2GsjyRNARnzcJI2w9ott7ACM9-7I4PmSCNYihFM9cDaLI8sjCGStWp1s22tbiKc" alt="purelin(n)" /></p>

The output of a linear transfer function is equal to its input: *a = n*. Neurons with this transfer function are used in the ADALINE networks.

## Log-Sigmoid Transfer Function:
<p align="center"><img src="https://lh3.googleusercontent.com/proxy/MeqT7M9IcjwNKU4TCmJFxvXmKIFpV5Npr0E_NMzyVNhIX3kT5tPQ5dpxGRHn4IgD5ZujKNlMeO3XhwRh9tlwueHGtN-7H8BpKVgQgzo" alt="logsig(n)" /></p>

This transfer function takes the input (which may have any value between plus and minus infinity) and squashes the output into the range 0 to 1, according to the expression:
<p align="center"><i>a=1/(1+e^(-n))        ; where e is the Euler's number</i></p>
The log-sigmoid transfer function is commonly used in multilayer networks that are trained using the backpropagation algorithm, in part because this function is differentiable.

