# Run Experiments on AWS

Suppose you are on a p2.xlarge instance.

If it is your first time on this instance, do
```bash
eval "$(curl -fsSL https://raw.githubusercontent.com/qobilidop/srcnn/master/install/create-gpu-env.sh)"
```

If conda environment was previously installed, simply do
```bash
source activate srcnn
```

Check updates of the repository
```bash
cd ~/srcnn
git pull
```

Finally, run the experiment
```bash
cd experiments
python run.py experiment.json
```

There is an [example experiment parameter file](https://github.com/qobilidop/srcnn/blob/master/experiments/srcnn-example.json) which you can reference to write your own.

That's it!