# Notes for the demo on Cedar and Compute Canada

_StatsGen Lab Meeting, March 19th, 2024 -- by Amanda Meuser_

After logging in, you should be in your home directory. This is denoted by a tilda (~) beside your username and the login node you're on. 

Try running the command below. This will print your working directory (the one you're currently in)

`pwd`

Now try running the commands below. They show us all files or subdirectories of our current working directory. 

`ls`

What do these flags do? What's the difference between them?

`ls -l`

`ls -lh`

We use cd to change directories. We type cd and then the location we're moving to. We can try moving into scratch (temporary file storage and optimal location for running jobs)

`cd scratch`

Try typing `ls` to see what's in the scratch directory. What happens?

If we want to move back up one directory, we can either type in the full, absolute path of the location we want to move to, or the relative path. (Think formal mailing address vs telling someone how to get to York Lanes from the Farquharson building)

Let's try typing in the absolute path for our home directory, to move there

`cd /home/<username>` (ex. /home/ameuser)

Now try moving back to scratch and then move up one using the relative path.
Also, you can use tab to autofill a directory name. Try typing "scr" then hitting tab to autofill the rest of "scratch".

`cd scratch`

`cd ..`

Where are we now? `..` means the previous directory, while `.` means the current working directory.
Because your home directory is a special starting place, there's also a short cut specific to it. Try going into scratch again, then using the ~ as a short cut.

`cd scratch`

`cd ~`

Let's create a document in our scratch folder, using my go-to text editor, nano. There are other ones, but this is what I use.

`cd scratch`

`nano test.txt`

Type some stuff in it, then save with Ctrl+S, and exit with Ctrl+X. 
View the file with head and less (tail does the opposite of head, but it's not obvious for small files).

`head test.txt`

`less test.txt` (hit q to exit)

What's the difference between these two commands?

To create a directory, use mkdir

`mkdir stuff`

`cd stuff`

`pwd`

We can delete this file with `rm`, and use `rm -r` for deleting directories. Be careful with `rm`!! There's no recycling bin. When you delete things, they're gone. 

`cd ..`

`rm test.txt`

`rm -r stuff`

To run jobs on the command line, we want to start an interactive session aka move to a compute node. These settings give us one hour and 4MB of memory.

`srun --pty --account="rrg-emandevi" -t 0-01:00:00 --mem=4000 /bin/bash` (replace rrg-emandevi with Eryn's account name)

We can now run scripts on the command line

`module load r`

`Rscript plotting_DIC.R EGM19_cc_allSpecies_DIC_trimmed.txt `

Yay it should have created some PDFs!! 

We can look at the `startingvals_loop_queuesub.sh` script and talk about what an sbatch script needs to have to be submitted to the slurm scheduler. 

Another tip that I haven't mentioned is that a single right click will paste anything that's in your clipboard