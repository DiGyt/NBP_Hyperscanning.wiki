# How to save a plot in a way that it can be edited later:

1. set folderpath where you want to save your plots:
> folder_path = "/net/store/nbp/projects/hyperscanning/study_project/<your_desired_folder>"

2. create plot
> ...

3. create fig object
> fig_name = plt.gcf()

4. save fig object
> pickle.dump(fig_name, open(folder_path + "fig_name.p", "wb"))

***
## If you want to edit this plot at a later point
1. Load fig object
> pickle.load(open(folder_path + 'fig_name.p','rb'))

2. edit first - eg.: 
> fig_name.axes[0].set_xlabel('new_xlabel')

> fig_name.axes[0].set_ylabel('new_ylabel')

3. plot after
> fig_name

***

