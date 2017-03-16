# Run Experiments on AWS

Suppose you are on a p2.xlarge instance.

If this is your first time on this instance, do
```bash
eval "$(curl -fsSL https://raw.githubusercontent.com/qobilidop/srcnn/master/install/create-gpu-env.sh)"
```

If conda environment was previously installed, simply do
```bash
source activate srcnn
```

Check any updates of the repository
```bash
cd srcnn
git pull
```

Finally, run the experiment
```bash
cd experiments/experiment-to-run
python run.py
```

That's it!