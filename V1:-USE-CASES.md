# USE CASE 1:
## Daily Revision Quizes

As a student, I should be able to practice the words that I have already learned and review my performance using graphs. Also I should be able to see how many words from each categories did I remember correctly

Sample user document in Db
`DUMMY_USER = {
    'userName':'test',

    'userPassword':'Pass',

    'words' : ['capricious', 'irate','cajole'],

    'test_scores':[
        {
            'test_type':'Revision',
            'date': date('2023-01-01'),
            'score': {
                'easy':3,
                'medium':4,
                'hard':10
            }
        },
        {
            'test_type':'Revision',
            'date': date('2023-01-01'),
            'score': {
                'easy':3,
                'medium':4,
                'hard':10
            }
        }
    ]
}`


# USE CASE 2:
## Profile Info

As a student, I should be able to see metrics like
1. Total words practice from all sections
2. Account information
3. Analytics of quizzes
4. Leaderboard ranking for daily quiz

# USE CASE 3:
## Word Practice
Two kinds of practice is preferred.
1. As a student, I should be able to practice the words of each difficulty according to my preferences. in sets of 20.
2. As a student I should get a practice set which is have a new set of words picked randomnly from the dataset and I should be prompted the word again so that. correct response prompted twice, incorrect prompted thrice.

# USE CASE 4:
## Analytics

As a Student I should be able to visualize my performance using line charts(for progress), Pie charts( distribution of words learned), stacked bar chart(detailed test performance)




