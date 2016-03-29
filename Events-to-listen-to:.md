### For Trace Services ( Occurs when there is a change in the JS code. Delay = 2.5 Sec)
       ea.publish('onEditorChanged', {
            js: editor.getValue(), 
            length: session.getLength(), 
            syntax: syntax,  
            cursor: curs
        });


### For Visualization (Occurs when a user copies an expression. Delay = immediately)         

         ea.publish('onVisRequest', payload);   

                     Where 
            payload = {
                     expression: expression,
                     row: editor.getCursorPosition().row +1,
                     column: editor.getCursorPosition().column+1
                    }   
