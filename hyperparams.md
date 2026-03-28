gamma = 0.99
learning_rate = 5e-4 
replay_buffer_size = 50000
target_update_freq = 1000   # steps
train_freq = 1              # per step

epsilon_start = 1.0
epsilon_end = 0.01
epsilon_decay = 50000

hidden_sizes = [64, 64]     # simple MLP

optimizer = Adam
loss = MSE