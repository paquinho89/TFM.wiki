`file=pd.read_csv('./data/dataset_news.csv', sep=',')
newsapi = NewsApiClient(api_key='9fe0d6dd387c40bc8cb5fdec346f0bda')
news_sources = newsapi.get_sources()
yesterday = str(date.today()- timedelta(1))
today = str(date.today())

app = dash.Dash()

app.layout = html.Div(children=[
        html.H1(children='News Classifier', style={'textAlign':'center'}),
    
        html.Div(children=[
                html.Label('What the chosen media organization is talking about?')], style={'textAlign': 'center'}),
                html.Div(id='space', style={'padding': 10}),
                dcc.Markdown('**Choose a media organization:**'),
                dcc.Dropdown(
                id='drop-down-media-source',
                options=[{'label': i, 'value': i} 
                for i in list(map(lambda x: x['id'], filter(lambda x: x['language']=='en', news_sources['sources'])))]
                ),
                html.Div(id='space1', style={'padding': 10}),
                dcc.Markdown('''**A Graph which classifies the news of the chosen media.
                Therefore, we can see the main topics of the selected media from yesterday to today.**
                NOTE: The graph takes a while to appear.'''),
                dcc.Graph(id='bar_graph',style={'overflowY': 'scroll', 'height': 500})
        ])

@app.callback(
    dash.dependencies.Output(component_id='bar_graph', component_property='figure'),
    #[dash.dependencies.Input('button', 'n_clicks')],
    [dash.dependencies.Input('drop-down-media-source', 'value')])


def get_news_today( source_media):
    all_articles = newsapi.get_everything(sources= source_media,
                                          from_param= yesterday,
                                          to= today,
                                          language='en')
    clean_text=[]
    for text in all_articles['articles']:
        #if the value of the ['content']key is a strig, it is putted in a new list (clean_text).
        if type(text['content'])==str:
            clean_text.append(text) 
    #-------------------------------------        
    
    le = preprocessing.LabelEncoder()
    le.fit(["business", "science and technology", "entertainment", "health"])

    x_axis=[]

    corpus_business=''
    corpus_sciencetechnology=''
    corpus_entertainment=''
    corpus_health=''
    #Entrenamos o noso modelo
    
    vectorizer = CountVectorizer()
    X = vectorizer.fit_transform(file['TITLE'])
    encoder = LabelEncoder()
    y = encoder.fit_transform(file['CATEGORY'])
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
    nb = MultinomialNB()
    classifier_model = nb.fit(X_train, y_train)
        
    #Predecimos os valores dos textos. Non pode haber ningún None type porque senon a predicción non che da ben.
    for i in range(len(clean_text)):
        prediction = nb.predict(vectorizer.transform([clean_text[i]['content']]))
        x_axis.append(list(le.inverse_transform(prediction)))
        ##Metems os textos de cada categoria no coorpus de business, entertainment science/technology e health
        if list(le.inverse_transform(prediction)) == ['entertainment']:
            corpus_business= corpus_business + '' + clean_text[i]['content']
        if list(le.inverse_transform(prediction)) == ['science and technology']:
            corpus_sciencetechnology= corpus_sciencetechnology + '' + clean_text[i]['content']
        if list(le.inverse_transform(prediction)) == ['entertainment']:
            corpus_entertainment= corpus_entertainment + '' + clean_text[i]['content']
        if list(le.inverse_transform(prediction)) == ['health']:
            corpus_health= corpus_health + '' + clean_text[i]['content']

    corpus=[corpus_business,corpus_sciencetechnology,corpus_entertainment,corpus_health]

    #The data is going 
    x_axis_list=[]
    for i in range(len(x_axis)):
        x_axis_list.append(x_axis[i][0])
    #Contamos as ocurrencias de cada tipo que aparece na base.
    x=Counter(x_axis_list)

    #NÚMERO DE NOTICIAS. de dnde son princialmente las noticias. Representamso os datos.
    labels, values = zip(*Counter(x_axis_list).items())
    
    indexes = np.array([label for label in labels])
    
    return {'data': [go.Bar(
            x= indexes,
            y= values)],
            'layout': go.Layout(
            xaxis=dict(tickangle=-15))}

app.css.append_css({'external_url': 'https://codepen.io/chriddyp/pen/bWLwgP.css'})

if __name__ == '__main__':
    app.run_server(debug=False) 
    `