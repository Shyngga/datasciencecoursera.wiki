Как обмениваться данными со статистиком
Это руководство для всех, кому нужно поделиться данными со статистиком или специалистом по обработке данных. Целевая аудитория, которую я имею в виду, такова:

Сотрудники, которым нужны статистики или специалисты по обработке данных для анализа данных для них
Студенты или аспиранты по различным дисциплинам ищут консультационных советов
Младшие студенты-статистики, чья работа состоит в том, чтобы сопоставлять/очищать / спорить наборы данных
Цель данного руководства состоит в том, чтобы дать некоторые инструкции о наилучшем способе обмена данными, чтобы избежать наиболее распространенных ловушек и источники задержки в переходе от сбора данных к анализу данных. Группа лук-порей работает с большим количество коллаборационистов и источник Номер один изменения скорости достижения результатов-это состояние данных когда они доберутся до группы лука-порея. Судя по моим беседам с другими статистиками, это справедливо почти повсеместно.

По моему глубокому убеждению, статистики должны иметь возможность обрабатывать данные в любом состоянии, в котором они поступают. Это важно чтобы увидеть необработанные данные, понять этапы конвейера обработки и иметь возможность включить скрытые источники данных. вариативность в анализе данных. С другой стороны, для многих типов данных этапы обработки хорошо документированы и стандартизированный. Таким образом, может быть выполнена работа по преобразованию данных из необработанной формы в непосредственно анализируемую форму прежде чем обратиться к статистику. Это может значительно ускорить время оборота, так как статистик этого не делает сначала нужно проработать все этапы предварительной обработки.

What you should deliver to the statistician
To facilitate the most efficient and timely analysis this is the information you should pass to a statistician:

The raw data.
A tidy data set
A code book describing each variable and its values in the tidy data set.
An explicit and exact recipe you used to go from 1 -> 2,3
Let's look at each part of the data package you will transfer.

The raw data
It is critical that you include the rawest form of the data that you have access to. This ensures that data provenance can be maintained throughout the workflow. Here are some examples of the raw form of data:

The strange binary file your measurement machine spits out
The unformatted Excel file with 10 worksheets the company you contracted with sent you
The complicated JSON data you got from scraping the Twitter API
The hand-entered numbers you collected looking through a microscope
You know the raw data are in the right format if you:

Ran no software on the data
Did not modify any of the data values
You did not remove any data from the data set
You did not summarize the data in any way
If you made any modifications of the raw data it is not the raw form of the data. Reporting modified data as raw data is a very common way to slow down the analysis process, since the analyst will often have to do a forensic study of your data to figure out why the raw data looks weird. (Also imagine what would happen if new data arrived?)

The tidy data set
The general principles of tidy data are laid out by Hadley Wickham in this paper and this video. While both the paper and the video describe tidy data using R, the principles are more generally applicable:

Each variable you measure should be in one column
Each different observation of that variable should be in a different row
There should be one table for each "kind" of variable
If you have multiple tables, they should include a column in the table that allows them to be joined or merged
While these are the hard and fast rules, there are a number of other things that will make your data set much easier to handle. First is to include a row at the top of each data table/spreadsheet that contains full row names. So if you measured age at diagnosis for patients, you would head that column with the name AgeAtDiagnosis instead of something like ADx or another abbreviation that may be hard for another person to understand.

Here is an example of how this would work from genomics. Suppose that for 20 people you have collected gene expression measurements with RNA-sequencing. You have also collected demographic and clinical information about the patients including their age, treatment, and diagnosis. You would have one table/spreadsheet that contains the clinical/demographic information. It would have four columns (patient id, age, treatment, diagnosis) and 21 rows (a row with variable names, then one row for every patient). You would also have one spreadsheet for the summarized genomic data. Usually this type of data is summarized at the level of the number of counts per exon. Suppose you have 100,000 exons, then you would have a table/spreadsheet that had 21 rows (a row for gene names, and one row for each patient) and 100,001 columns (one row for patient ids and one row for each data type).

If you are sharing your data with the collaborator in Excel, the tidy data should be in one Excel file per table. They should not have multiple worksheets, no macros should be applied to the data, and no columns/cells should be highlighted. Alternatively share the data in a CSV or TAB-delimited text file. (Beware however that reading CSV files into Excel can sometimes lead to non-reproducible handling of date and time variables.)

The code book
For almost any data set, the measurements you calculate will need to be described in more detail than you can or should sneak into the spreadsheet. The code book contains this information. At minimum it should contain:

Information about the variables (including units!) in the data set not contained in the tidy data
Information about the summary choices you made
Information about the experimental study design you used
In our genomics example, the analyst would want to know what the unit of measurement for each clinical/demographic variable is (age in years, treatment by name/dose, level of diagnosis and how heterogeneous). They would also want to know how you picked the exons you used for summarizing the genomic data (UCSC/Ensembl, etc.). They would also want to know any other information about how you did the data collection/study design. For example, are these the first 20 patients that walked into the clinic? Are they 20 highly selected patients by some characteristic like age? Are they randomized to treatments?

A common format for this document is a Word file. There should be a section called "Study design" that has a thorough description of how you collected the data. There is a section called "Code book" that describes each variable and its units.

How to code variables
When you put variables into a spreadsheet there are several main categories you will run into depending on their data type:

Continuous
Ordinal
Categorical
Missing
Censored
Непрерывные переменные - это все, что измеряется в количественной шкале, которая может быть любым дробным числом. Образец было бы что-то вроде веса, измеряемого в килограммах. Порядковые данные - это данные, которые имеют фиксированную, малую ( Это могут быть, например, ответы на опросы, где выбор таков: плохой, справедливый, хороший. Категориальные данные - это данные, где есть это несколько категорий, но они не упорядочены. Одним из примеров может быть секс: мужской или женский. Это кодирование привлекательно, потому что оно само документируется. Недостающие данные есть ли данные это ненаблюдаемо, и вы не знаете механизма. Вы должны кодировать отсутствующие значения как NA. Цензурированные данные - это данные где вы на каком-то уровне знаете механизм упущения. Распространенными примерами являются измерения, находящиеся ниже предела обнаружения или пациент, потерявшийся для последующего наблюдения. Они также должны быть закодированы, как NAесли бы у вас не было данных. Но вы должны это сделать кроме того, добавьте новый столбец в ваши аккуратные данные под названием "VariableNameCensored" , который должен иметь значения TRUEif censored и FALSE если нет. В книге кодов вы должны объяснить, почему эти значения отсутствуют. Это абсолютно важно, чтобы сообщить к аналитику, если есть причина, по которой вы знаете о том, что некоторые данные отсутствуют. Вы также не должны вменять/ составлять/ отбросьте недостающие наблюдения.

В общем, старайтесь избегать кодирования категориальных или порядковых переменных в виде чисел. Когда вы вводите значение для секса в поле tidy данные, это должны быть" мужские "или"женские". Порядковые значения в наборе данных должны быть "плохими", "справедливыми" и "хорошими", а не 1 ,2, 3. Это позволит избежать возможных путаниц относительно того, в каком направлении идут эффекты, и поможет выявить ошибки кодирования.

Всегда кодируйте каждую часть информации о ваших наблюдениях с помощью текста. Например, если вы храните данные в Excel и используете форму цветного текста или форматирование фона ячейки для указания информации о наблюдении ("красные переменные записи наблюдались в эксперименте 1.") тогда эта информация не будет экспортирована (и будет потеряна!) когда данные экспортируются в виде необработанного текста. Каждый фрагмент данных должен быть закодирован как фактический текст, который может быть экспортирован.

Список инструкций/скрипт
Возможно, вы слышали это раньше, но воспроизводимость-это большое дело в вычислительной науке. Это означает, что когда вы представляете свою статью, рецензенты и весь остальной мир должны быть в состоянии точно воспроизвести ее анализ от исходных данных до конечных результатов. Если вы пытаетесь быть эффективным, вы, вероятно, будете выполнять некоторые шаги обобщения / анализа данных перед тем, как данные можно считать аккуратными.

Идеальная вещь, которую вы можете сделать при выполнении суммирования, - это создать компьютерный сценарий (inR,Python, или что-то еще) это принимает необработанные данные в качестве входных данных и производит аккуратные данные, которыми Вы делитесь, как выходные данные. Вы можете попробовать запустить свой сценарий пару раз и посмотреть, дает ли код тот же результат.

In many cases, the person who collected the data has incentive to make it tidy for a statistician to speed the process of collaboration. They may not know how to code in a scripting language. In that case, what you should provide the statistician is something called pseudocode. It should look something like:

Step 1 - take the raw file, run version 3.1.2 of summarize software with parameters a=1, b=2, c=3
Step 2 - run the software separately for each sample
Step 3 - take column three of outputfile.out for each sample and that is the corresponding row in the output data set
You should also include information about which system (Mac/Windows/Linux) you used the software on and whether you tried it more than once to confirm it gave the same results. Ideally, you will run this by a fellow student/labmate to confirm that they can obtain the same output file you did.

What you should expect from the analyst
When you turn over a properly tidied data set it dramatically decreases the workload on the statistician. So hopefully they will get back to you much sooner. But most careful statisticians will check your recipe, ask questions about steps you performed, and try to confirm that they can obtain the same tidy data that you did with, at minimum, spot checks.

You should then expect from the statistician:

An analysis script that performs each of the analyses (not just instructions)
The exact computer code they used to run the analysis
All output files/figures they generated.
This is the information you will use in the supplement to establish reproducibility and precision of your results. Each of the steps in the analysis should be clearly explained and you should ask questions when you don't understand what the analyst did. It is the responsibility of both the statistician and the scientist to understand the statistical analysis. You may not be able to perform the exact analyses without the statistician's code, but you should be able to explain why the statistician performed each step to a labmate/your principal investigator.

Contributors
Jeff Leek - Wrote the initial version.
L. Collado-Torres - Fixed typos, added links.
Nick Reich - Added tips on storing data as text.
Nick Horton - Minor wording suggestions.
