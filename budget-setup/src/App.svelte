<script>
  import { setContext,onMount,afterUpdate} from "svelte";
import Github from "./Github.svelte";
import GithubAwait from "./GithubAwait.svelte";
  //components
  import Navbar from "./Navbar.svelte";
  import ExpenseList from "./ExpensesList.svelte";
  import Totals from "./Total.svelte";
  import ExpenseForm from "./ExpenseForm.svelte";
  import Modal from "./Modal.svelte";
  //data
  // import expensesData from "./expenses";
  // import { current_component } from "svelte/internal";


  //variables
  let expenses = [];
  //set editing variables
  let setName="";
  let setAmount=null;
  let setId=null;
  //toggle form variables
  let isFormOpen=false;
  //reactive
  $: isEditing=setId?true:false;
  $: total = expenses.reduce((acc, curr) => {
    return (acc += curr.amount);
  }, 0);
  //functions
function showForm(){
  isFormOpen=true;
}
function hideForm(){
  isFormOpen=false;
  setName='';
  setAmount=null;
  setId=null;
}

  function removeExpense(id) {
    expenses = expenses.filter((item) => item.id !== id);
    setLocalStorage();
  }
  function clearExpenses() {
    expenses = [];
    
  }
  function addExpense({ name, amount }) {
    // console.log(name,amount)
    let expense = { id: Math.random() * Date.now(), name, amount };
    expenses=[expense,...expenses];
   
  }
function setModifiedExpense(id){
  let expense=expenses.find(item=>item.id===id);
  // console.log(expense)
setId=expense.id;
setName=expense.name;
setAmount=expense.amount;
showForm();
// console.log({setId,setAmount,setName})
}
function editExpense({name,amount}){
  // console.log({name,amount})
  expenses=expenses.map(item=>{
    return item.id===setId ? {...item,name,amount} :{...item};

  });
  setId=null;
  setAmount=null;
  setName="";
  
}

  //context
  setContext("remove", removeExpense);
    setContext("modify", setModifiedExpense);

  //local storage
  function setLocalStorage(){
    localStorage.setItem('expenses',JSON.stringify(expenses));
  }
  onMount(()=>{
    expenses=localStorage.getItem('expenses')?
    JSON.parse(localStorage.getItem("expenses")):[]
  })
  afterUpdate(()=>{
    console.log("After update")
     setLocalStorage();
  })

</script>

<Navbar {showForm} />
<main class="content">

<!-- <GithubAwait /> -->


  <!-- <Github /> -->



 {#if isFormOpen}
 <Modal>
  <ExpenseForm {addExpense}  name={setName} 
  amount={setAmount}
   {isEditing}
    {editExpense}
    {hideForm}/>
    </Modal>
  {/if}
  <Totals title="total expenses" {total}></Totals>
  <ExpenseList {expenses} />
  <button
    type="button"
    class="btn btn-primary
btn-block"
    on:click={clearExpenses}
  >
    clear expenses
  </button> 
</main>

  
