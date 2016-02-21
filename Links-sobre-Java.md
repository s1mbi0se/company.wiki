Lista de bons materiais e links compartilhados por nossa equipe que dizem respeito à linguagem Java e outros assuntos relacionados.

## Dicas de Java

### printStackTrace não é seu amigo

Exception.printStackTrace() exibe o stack em memória da JVM para aquela thread de execução. Porém, este método usa sempre o standard error stream (http://en.wikipedia.org/wiki/Standard_error_stream#Standard_error_.28stderr.29). Como rodamos as nossas apps em várias maneiras distintas, o stderr não é  constante e isto pode significar perder o log do erro, o que vai deixar todos nós loucos se tivermos que investigar um problema em produção.

Outra coisa a evitar:

	} catch (Exception e) {
		e.printStackTrace();
		throw new DataGrinderException(e);
	}

ao invés de fazer o acima, faça apenas um throw OU log o erro. O que esta acima apenas duplica o tamanho do log desnecessariamente. Decida se é uma exceção que o usuário deverá saber recuperar-se dela ele mesmo, ou se o usuário do seu método não pode recuperar-se desta exceção. Se o usuário vai decidir o que fazer, faça um throw. Se o usuário não pode se recuperar disto, log a exceção.

### Log4j

Adicione nos scripts e nas VM args no eclipse via "run configuration" a linha abaixo, apontando pro log correto. Desta forma, não precisamos ficar copiando o conteúdo de um arquivo pro outro, o que pode causar um problema como o que estamos sofrendo atualmente, pois o log de dev foi para prod, e isto esta usando todo os espaço em disco disponível em menos de um dia.

    -Dlog4j.configuration=log4j.dev.properties

Se a linha não estiver configurada, você encontrará um erro semelhante a este:

    log4j:WARN No appenders could be found for logger (org.mortbay.log).
    log4j:WARN Please initialize the log4j system properly.
    log4j:WARN See http://logging.apache.org/log4j/1.2/faq.html#noconfig for more info.

### ifs
No exemplo abaixo, se uma alteração ocorrer, haverão 3 linhas alteradas

	if (factory == null)
		return null;

	if (factory == null) { // esta linha mudou
		processSomething(); // esta linha mudou 
		return null;
        } // e esta linha mudou 

Neste exemplo, só há uma alteração

	if (factory == null) {
		return null;
	}

	if (factory == null) {
		processSomething(); // só esta linha mudou
		return null;
	}

Isto é importante, na hora de avaliar pull requests ou mesmo comparar mudanças. Se você digitar o primeiro '{' o eclipse fecha isto pra você. Quando você tiver que comparar várias mudanças ao mesmo tempo, você irá agradecer quem codifica neste estilo.

### Usar primitivos ou objetos? 

Resposta: Primitivos. Por que? Por que eu disse! No mais evite primitive wrappers a menos que eles sejam absolutamente necessários, como por exemplo, se você precisar usar um ponto flutuante pra calcular algo, use BigDecimal.
Usar os wrappers causam problemas de performance e memória. Tem compiladores que são mais inteligentes e acabam otimizando isto pra você, mas como eu vivo dizendo, eu sou paranóico...
Leia isto: http://www.javaspecialists.co.za/archive/Issue090.html

### Singleton

From http://stackoverflow.com/questions/70689/what-is-an-efficient-way-to-implement-a-singleton-pattern-in-java

Item 77: Pop Quiz: Is This Class a Singleton?
public class Elvis implements Serializable {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() { }
    private final String[] favoriteSongs =
        { "Hound Dog", "Heartbreak Hotel" };
    public void printFavorites() {
        System.out.println(Arrays.toString(favoriteSongs));
    }
    private Object readResolve() {
        return INSTANCE;
    }
}
￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼30
￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼
￼Answer: Unfortunately Not
The first edition oversold the power of readResolve •Elvis has a nontransient field (favoriteSongs)
• Cleverly crafted attack can save reference to deserialized Elvis instance when this field is deserialized
– See ElvisStealer for details (Item 77)
• readResolve works only if all fields are transient
￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼31
￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼
The Solution—Enum Singleton Pattern
The Right Way to Implement a Serializable Singleton
public enum Elvis {
    INSTANCE;
    private final String[] favoriteSongs =
        { "Hound Dog", "Heartbreak Hotel" };
    public void printFavorites() {
        System.out.println(Arrays.toString(favoriteSongs));
    }
}

"This approach is functionally equivalent to the public field approach, except that it is more concise, provides the serialization machinery for free, and provides an ironclad guarantee against multiple instantiation, even in the face of sophisticated serialization or reflection attacks. While this approach has yet to be widely adopted, a single-element enum type is the best way to implement a singleton."