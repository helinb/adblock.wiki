## abpcheck 
* abpcheck is a command line utility to verify AdBlockPlus rules.Running: 
* $ abpcheck easylist.txt
* prints any rules which cannot be parsed by adblock package.

## adblocak
* adblock Package implements a parser and a matcher for AdBlockPlus rules.
* import "github.com/pmezard/adblock/adblock"

The syntax of AdBlockPlus rules is partially defined in https://adblockplus.org/en/filter-cheatsheet and https://adblockplus.org/en/filters.

To parse rules and build a matcher:

matcher := adblock.NewMatcher()
fp, err := os.Open("easylist.txt")
...
rules, err := adblock.ParseRules(fp)
for _, rule := range rules {
	err = matcher.AddRule(rule, 0)
	...
}

To match HTTP requests:

host := r.URL.Host
if host == "" {
	host = r.Host
}
rq := adblock.Request{
	URL: r.URL.String(),
	Domain: host,
	// possibly fill OriginDomain from Referrer header
	// and ContentType from HTTP response Content-Type.
}
matched, id := matcher.Match(rq)
if matched {
	// Use the rule identifier to print which rules was matched
}

Index

    Constants
    Variables
    func ParseRules(r io.Reader) ([]*Rule, error)
    type Request
    type Rule
        func ParseRule(s string) (*Rule, error)
        func (r *Rule) HasContentOpts() bool
        func (r *Rule) HasOpts() bool
    type RuleMatcher
        func NewMatcher() *RuleMatcher
        func (m *RuleMatcher) AddRule(rule *Rule, ruleId int) error
        func (m *RuleMatcher) Match(rq *Request) (bool, int)
        func (m *RuleMatcher) String() string
    type RuleOpts
        func NewRuleOpts(s string) (RuleOpts, error)
    type RulePart

Package Files

rules.go
Constants

const (
    Exact        = iota // string to match
    Wildcard     = iota // *
    Separator    = iota // ^
    StartAnchor  = iota // |
    DomainAnchor = iota // ||

    Root      = iota
    Substring = iota // Wildcard + Exact
)

Variables

var (
    NullOpts = RuleOpts{}
)

func ParseRules

func ParseRules(r io.Reader) ([]*Rule, error)

ParseRules returns the sequence of rules extracted from supplied reader content.
type Request

type Request struct {
    // URL is matched against rule parts. Mandatory.
    URL string
    // Domain is matched against optional domain or third-party rules
    Domain string
    // ContentType is matched against optional content rules. This
    // information is often available only in client responses. Filters
    // may be applied twice, once at request time, once at response time.
    ContentType string
    // OriginDomain is matched against optional third-party rules.
    OriginDomain string
}

Request defines client request properties to be matched against a set of rules.
type Rule

type Rule struct {
    // The original string representation
    Raw string
    // Exception is true for exclusion rules (prefixed with "@@")
    Exception bool
    // Parts is the sequence of RulePart matching URLs
    Parts []RulePart
    // Opts are optional rules applied to content
    Opts RuleOpts
}

Rule represents a complete adblockplus rule.
func ParseRule

func ParseRule(s string) (*Rule, error)

ParseRule parses a single rule.
func (*Rule) HasContentOpts

func (r *Rule) HasContentOpts() bool

func (*Rule) HasOpts

func (r *Rule) HasOpts() bool

type RuleMatcher

type RuleMatcher struct {
    // contains filtered or unexported fields
}

RuleMatcher implements a complete set of include and exclude AdblockPlus rules.
func NewMatcher

func NewMatcher() *RuleMatcher

NewMatcher returns a new empty matcher.
func (*RuleMatcher) AddRule

func (m *RuleMatcher) AddRule(rule *Rule, ruleId int) error

AddRule adds a rule to the matcher. Supplied rule identifier will be returned by Match().
func (*RuleMatcher) Match

func (m *RuleMatcher) Match(rq *Request) (bool, int)

Match applies include and exclude rules on supplied request. If the request is accepted, it returns true and the matching rule identifier.
func (*RuleMatcher) String

func (m *RuleMatcher) String() string

String returns a textual representation of the include and exclude rules, matching request with or without content.
type RuleOpts

type RuleOpts struct {
    Raw              string
    Collapse         *bool
    Document         bool
    Domains          []string
    ElemHide         bool
    Image            *bool
    Media            *bool
    Object           *bool
    ObjectSubRequest *bool
    Other            *bool
    Popup            *bool
    Script           *bool
    Stylesheet       *bool
    SubDocument      *bool
    ThirdParty       *bool
    XmlHttpRequest   *bool
}

RuleOpts defines custom rules applied to content once the URL part has been matched by the RuleParts.
func NewRuleOpts

func NewRuleOpts(s string) (RuleOpts, error)

NewRuleOpts parses the rule part following the '$' separator and return content matching options.
type RulePart

type RulePart struct {
    // Rule type, like Exact, Wildcard, etc.
    Type int
    // Rule part string representation
    Value string
 }

 RulePart is the base component of rules. It represents a single matching element, like an exact match, a wildcard, a domain anchor...

## adstop
 adstop is an ad-blocking transparent HTTP/HTTPS proxy.
 It was designed to run on low power, low memory ARM devices and serve a couple of clients, mostly old smartphones which cannot run adblockers themselves.

Before using it, you have to configure your devices and network to make it accessible as a transparent proxy. One way to achieve this is to install a VPN on the server side and redirect all HTTP/HTTPS traffic to the proxy with routing rules. Then make the client browse through the VPN.

HTTPS filtering requires the proxy to intercept the device traffic and decrypt it. To allow this, you have to generate a certificate and add it to your device.

You also need to generate a certificate

$ adstop -http localhost:1080 \
-https localhost:1081 \
-cache .adstop	\
-max-age 24h \		  
-ca-cert /path/to/ca.cert \
-ca-key /path/to/ca.key   \
https://easylist-downloads.adblockplus.org/easylist.txt \
some_local_list.txt

starts the proxy and makes it listen on HTTP on port 1080, HTTPS on port 1081, fetch and load rules from easylist and a local file, cache easylist in an .adstop/ directory and refresh it every 24 hours.

## INSTALL
* git clone  https://github.com/pmezard/adblock
* export GOPATH=/opt/adblock/adstop
* cd /opt/adblock/adstop
* go get
* go build
* go install 

*
* #export GOPATH=/opt/adblock/adblock
* #cd /opt/adblock/adblock
* #go get -u github.com/pmezard/adblock/adblock


