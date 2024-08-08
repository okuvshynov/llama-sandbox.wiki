### llama70 @ fp16

No speculation
```
time ./llama-cli -m ../llms/gguf/llama3.1.70b.f16.inst.gguf -n 512 -c 4096 -f ../llama_duo/test_prompt.txt -ngl 99

llama_print_timings:        load time =    5704.32 ms
llama_print_timings:      sample time =      22.17 ms /   512 runs   (    0.04 ms per token, 23090.11 tokens per second)
llama_print_timings: prompt eval time =     547.92 ms /    35 tokens (   15.65 ms per token,    63.88 tokens per second)
llama_print_timings:        eval time =  107556.41 ms /   511 runs   (  210.48 ms per token,     4.75 tokens per second)
llama_print_timings:       total time =  108173.03 ms /   546 tokens

1.56s user 5.04s system 5% cpu 1:54.20 total
```

4 tokens speculation
```
time ./_build/duo -m ../llms/gguf/llama3.1.70b.f16.inst.gguf -md ../llms/gguf/llama8b.fp16.inst.gguf -f ./test_prompt.txt -n 512 --draft 4 -ngl 99 -ngld 0 -c 4096

tokens: 514 tps: 6.51197
ggml_metal_free: deallocating
./_build/duo -m ../llms/gguf/llama3.1.70b.f16.inst.gguf -md  -f  -n 512  4  9  1015.31s user 26.31s system 1136% cpu 1:31.65 total

```

5 tokens speculation
```
time ./_build/duo -m ../llms/gguf/llama3.1.70b.f16.inst.gguf -md ../llms/gguf/llama8b.fp16.inst.gguf -f ./test_prompt.txt -n 512 --draft 5 -ngl 99 -ngld 0 -c 4096
1138.39s user 26.48s system 1300% cpu 1:29.59 total
```

**5 token speculation + Q6 draft model:**

```
time ./_build/duo -m ../llms/gguf/llama3.1.70b.f16.inst.gguf -md ../llms/gguf/llama8b.Q6_K.inst.gguf -f ./test_prompt.txt -n 512 --draft 5 -ngl 99 -ngld 0 -c 4096
tokens: 516 tps: 8.07657
ggml_metal_free: deallocating
./_build/duo -m ../llms/gguf/llama3.1.70b.f16.inst.gguf -md  -f  -n 512  5  9  595.52s user 14.90s system 773% cpu 1:18.91 total
```

This seems working pretty good, likely there's less contention over ram bw.


