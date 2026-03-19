For reference: https://github.com/karpathy/autoresearch, use the methods in this project to auto optimize the trading strategy.

Your goal: minimize held-out loss on a fixed FineWeb dataset while staying within a strict 16 MB artifact limit (weights + training code combined) and a 10-minute training budget on 8×H100s.（you have a M1 max macbook, so for now you can run test locally）