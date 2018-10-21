
<!doctype html>
<html lang="en">
<head>
	<meta charset="utf-8" />
	<link rel="icon" type="image/png" href="assets/img/favicon.ico">
	<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" /> 

	<title>Juniper Dashboard by Juniper Consulting Group</title>

	<meta content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0" name="viewport" />
    <meta name="viewport" content="width=device-width" />


    <!-- Bootstrap core CSS     -->
    <link href="assets/css/bootstrap.min.css" rel="stylesheet" /> 

    <!-- Animation library for notifications   -->
    <link href="assets/css/animate.min.css" rel="stylesheet"/>

    <!--  Light Bootstrap Table core CSS    -->
    <link href="assets/css/light-bootstrap-dashboard.css" rel="stylesheet"/>


    <link href="assets/css/demo.css" rel="stylesheet" />


    <!--     Fonts and icons     -->
     
    <link href="http://fonts.googleapis.com/css?family=Roboto:400,700,300" rel="stylesheet" type="text/css">
    <link href="assets/css/pe-icon-7-stroke.css" rel="stylesheet" />
	
	<link href="https://fonts.googleapis.com/icon?family=Material+Icons"
      rel="stylesheet"> 
	
	<link href="https://use.fontawesome.com/releases/v5.0.6/css/all.css" rel="stylesheet">

</head>
<body>

<div class="wrapper">
    <div class="sidebar" data-color="green" data-image="assets/img/sidebar-5.jpg">

    <!--

        Tip 1: you can change the color of the sidebar using: data-color="blue | azure | green | orange | red | purple"
        Tip 2: you can also add an image using data-image tag

    -->

    	<div class="sidebar-wrapper">
            <div class="logo">
                <a href="https://www.juniperconsultinggroup.com/" class="simple-text">
                    Juniper Dashboard
                </a>
            </div>

               <ul class="nav">
                <li>
                    <a href="dashboard.html">
                      <i class="material-icons">dashboard</i>
                        <p>Dashboard</p> 
                    </a>
                </li>
                <li>
                    <a href="add_data.html">
                        <i class="fas fa-user-plus"></i>
                        <p>Add Data</p>
                    </a>
                </li>
                <li>
                    <a href="view_data.html">
                        <i class="fas fa-eye"></i>
                        <p>View Data</p>
                    </a>
                </li>
                <li>
                    <a href="update_data.html">
                        <i class="fas fa-edit"></i>
                        <p>Update Data</p>
                    </a>
                </li>
                <li>
                    <a href="delete_data.html">
                        <i class="fas fa-eraser"></i>
                        <p>Delete Data</p>
                    </a>
                </li>
				<li class="active-pro">
                </li>
            </ul>
			
    	</div>
    </div>

    <div class="main-panel">
        <nav class="navbar navbar-default navbar-fixed">
            <div class="container-fluid">
                <div class="navbar-header">
                    <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#navigation-example-2">
                        <span class="sr-only">Toggle navigation</span>
                        <span class="icon-bar"></span>
                        <span class="icon-bar"></span>
                        <span class="icon-bar"></span>
                    </button>
                    
                </div>
                <div class="collapse navbar-collapse">
                    <ul class="nav navbar-nav navbar-left">
                        <li>
                            <a href="dashboard.html">
                               <i class="material-icons">dashboard</i>
                            </a> 
                        </li>
                        <li class="dropdown">
                              <a href="#" class="dropdown-toggle" data-toggle="dropdown">
                                    <i class="fa fa-edit"></i> 
                                    <b class="caret"></b>
                                
                              </a>
                              <ul class="dropdown-menu">
                                <li><a href="update_data.html">Update Data</a></li>
                               
                              </ul>
                        </li>
                        <li>
              
                        </li>
                    </ul>

                    <ul class="nav navbar-nav navbar-right">
                        <li>
                           <a href="view_data.html">
                               View Data
                            </a>
                        </li>
                       <li class="dropdown">
                              <a href="#" class="dropdown-toggle" data-toggle="dropdown">
                                    Add
                                    <b class="caret"></b>
                              </a>
                              <ul class="dropdown-menu">
								    <li><a href="add_data.html">Add Data</a></li>
                                <li><a href="insert_users.html">Add to Users</a></li>
                                <li><a href="insert_clients.html">Add to Clients</a></li>
                                <li><a href="insert_invoices.html">Add to Invoices</a></li>
                                <li><a href="insert_product.html">Add to Product</a></li>
                                <li><a href="insert_expenses.html">Add to Expenses</a></li>
								  <li><a href="insert_costs.html">Add to Costs</a></li>
								  <li><a href="insert_updates.html">Add to Updates</a></li>
								  <li><a href="insert_tasks.html">Add to Tasks</a></li>
                           
                              </ul>
                        </li>
                        <li>
                            <a href="delete_data.html">
                                Delete
                            </a>
                        </li>
                    </ul>
                </div>
            </div>
        </nav> 


        <div class="content">
            <div class="container-fluid">
                <div class="row">
                    <div class="col-md-4">
                        <div class="card">
                            <div class="header">
                                <h4 class="title">Add Data</h4>
                                
                            </div>
                            <div class="content">
                                <div><a href="add_data.html"><img src="Images/add_data.ico" alt="Add Data image" ></a></div>
								<br>

                                <div class="footer">
                                 
                                    <hr>
                                    <div class="stats">
                                       This is Juniper's Add Data section. Please click "Enter" below!
										<br>
										<br>
										<a href="add_data.html" style="font-size: 20px;">Enter</a>
										
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="col-md-8">
                        <div class="card">
                            <div class="header">
                                <h4 class="title">View Data</h4>
                                
                            </div>
                            <div class="content">
                               <div><a href="view_data.html"><img src="Images/view_data_I.png" alt="View Data image" height="50%" width="50%"></a></div>
                                <div class="footer">
                                 
                                    <hr>
                                    <div class="stats">
                                       For your viewing pleasure, check out all Juniper Database Data below! 
										<br>
										<br>
										<a href="view_data.html" style="font-size: 20px;">Enter</a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

 

                <div class="row">
                    <div class="col-md-6">
                        <div class="card ">
                            <div class="header">
                                <h4 class="title">Update Data</h4>
                              
                            </div>
                            <div class="content">
                               <div><a href="update_data.html"><img src="Images/update_data.png" alt="Update Data image" ></a></div>
                                    <hr>
                                    <div class="stats">
                                       When in need to make updates to the Juniper database, start below!
										<br>
										<br>
										<a href="update_data.html" style="font-size: 20px;">Enter</a>
                                    </div> 
                                </div>
                            </div>
                        </div>
                    </div>
				
				 <div class="row">
                    <div class="col-md-6">
                        <div class="card ">
                            <div class="header">
                                <h4 class="title">Delete Data</h4>
                              
                            </div>
                            <div class="content">
                                 <div><a href="delete_data.html"><img src="Images/delete_data.png" alt="Delete Data image" ></a></div>
                                    <hr>
                                    <div class="stats">
                                       When in need to delete some data from the Juniper database, start below!
										<br>
										<br>
										<a href="delete_data.html" style="font-size: 20px;">Enter</a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </div>


        <footer class="footer">
            <div class="container-fluid">
                <nav class="pull-left">
                    <ul>
                        <li>
                            <a href="dashboard.html">
                                Home
                            </a>
                        </li>
                        <li>
                            <a href="add_data.html">
                                Add
                            </a>
                        </li>
                        <li>
                            <a href="view_data.html">
                                View
                            </a>
                        </li>
                        <li>
                            <a href="update_data.html">
                              Update
                            </a>
                        </li>
						 <li>
                            <a href="delete_data.html">
                               Delete
                            </a>
                        </li>
                    </ul>
                </nav>
                <p class="copyright pull-right">
                    &copy; 2018 <a href="https://www.juniperconsultinggroup.com/">Juniper Consulting Group</a>
                </p>
            </div>
        </footer>

     
</div> 


</body>

    <!--   Core JS Files   -->
    <script src="assets/js/jquery-1.10.2.js" type="text/javascript"></script>
	<script src="assets/js/bootstrap.min.js" type="text/javascript"></script>

	<!--  Checkbox, Radio & Switch Plugins -->
	<script src="assets/js/bootstrap-checkbox-radio-switch.js"></script>

	<!--  Charts Plugin -->
	<script src="assets/js/chartist.min.js"></script>

    <!--  Notifications Plugin    -->
    <script src="assets/js/bootstrap-notify.js"></script>

    <!--  Google Maps Plugin    -->
    <script type="text/javascript" src="https://maps.googleapis.com/maps/api/js?sensor=false"></script>


	<script src="assets/js/light-bootstrap-dashboard.js"></script>

	
	<script src="assets/js/demo.js"></script>

	<script type="text/javascript">
    	$(document).ready(function(){

        	demo.initChartist();

        	$.notify({
            	
            	message: "Welcome to <b>Juniper Dashboard</b> - Juniper Consulting Group's Integrated Database and Central Management System. Stay tuned for more features!"

            },{
                type: 'info',
                timer: 4000
            });

    	});
	</script>

</html>

