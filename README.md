using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Data.SqlClient;

namespace UNI_COPPEL
{
    public partial class cmbPuesto : Form
    {
        string connectionString = @"Data Source=LAPTOP-51KCKFV1\SQLEXPRESS;Initial Catalog=BD_UNI;Integrated Security=True";
        public cmbPuesto()
        {
            InitializeComponent();
        }

        private void btnMostrar_Click_1(object sender, EventArgs e)
        {
            // string connectionString = @"Data Source=LAPTOP-51KCKFV1\SQLEXPRESS;Initial Catalog=BD_UNI;Integrated Security=True";
            string query = @"
        SELECT
    e.noEmpleado,
    CONCAT(e.nombre, ' ', e.apellidoP, ' ', e.apellidoM) AS nombreCompleto,
    e.fechaNacimiento,
    e.RFC,
    ct.nombreCentro,
    p.descripcion AS descripcionPuesto,
    CASE 
        WHEN e.directivo = 1 THEN 'si' 
        ELSE 'no' 
    END AS esDirectivo
	FROM Empleado e
INNER JOIN centroTrabajo ct ON e.centroTrabajo = ct.noCentro
INNER JOIN puestos p ON e.puesto = p.noPuesto;
";

            using (SqlConnection connection = new SqlConnection(connectionString))
            {
                try
                {
                    SqlDataAdapter adapter = new SqlDataAdapter(query, connection);
                    DataTable tabla = new DataTable();
                    adapter.Fill(tabla);
                    dataGridView1.DataSource = tabla;
                }
                catch (Exception ex)
                {
                    MessageBox.Show("Error al cargar los datos: " + ex.Message);
                }
            }
        }
        private void btnInsertar_Click_1(object sender, EventArgs e)
        {
            // Validar que ningún TextBox esté vacío
            if (
             //string.IsNullOrWhiteSpace(txtNoEmpleado.Text) ||
             string.IsNullOrWhiteSpace(txtNombre.Text) ||
             string.IsNullOrWhiteSpace(txtApellidoP.Text) ||
             string.IsNullOrWhiteSpace(txtApellidoM.Text) ||
             string.IsNullOrWhiteSpace(txtFechaNacimiento.Text) ||
             //string.IsNullOrWhiteSpace(txtRFC.Text) ||
             string.IsNullOrWhiteSpace(txtCentroTrabajo.Text) ||
             string.IsNullOrWhiteSpace(txtPuesto.Text) ||
             string.IsNullOrWhiteSpace(txtDirectivo.Text))
            {
                MessageBox.Show("Por favor, llena todos los campos antes de continuar.", "Campos Vacíos", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }
            try
            {
                using (SqlConnection con = new SqlConnection(connectionString))
                {
                    con.Open();

                    string query = @"INSERT INTO Empleado
                                    (nombre, apellidoP, apellidoM, fechaNacimiento, centroTrabajo, puesto, directivo) 
                                    VALUES 
                                    (@nombre, @apellidoP, @apellidoM, @fechaNacimiento, @centroTrabajo, @puesto, @directivo)";

                    using (SqlCommand cmd = new SqlCommand(query, con))
                    {
                        //cmd.Parameters.AddWithValue("@noEmpleado", txtNoEmpleado.Text);
                        cmd.Parameters.AddWithValue("@nombre", txtNombre.Text);
                        cmd.Parameters.AddWithValue("@apellidoP", txtApellidoP.Text);
                        cmd.Parameters.AddWithValue("@apellidoM", txtApellidoM.Text);
                        cmd.Parameters.AddWithValue("@fechaNacimiento", txtFechaNacimiento.Text);
                        //cmd.Parameters.AddWithValue("@RFC", txtRFC.Text);
                        cmd.Parameters.AddWithValue("@centroTrabajo", txtCentroTrabajo.Text);
                        cmd.Parameters.AddWithValue("@puesto", txtPuesto.Text);
                        cmd.Parameters.AddWithValue("@directivo", txtDirectivo.Text);

                        cmd.ExecuteNonQuery();
                        MessageBox.Show("Registro insertado correctamente.", "Éxito", MessageBoxButtons.OK, MessageBoxIcon.Information);
                    }
                }

                CargarDatos(); // Refrescar DataGridView
            }
            catch (Exception ex)
            {
                MessageBox.Show("Error al insertar datos: " + ex.Message, "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void CargarDatos()
        {
            using (SqlConnection con = new SqlConnection(connectionString))
            {
                SqlDataAdapter da = new SqlDataAdapter("SELECT * FROM Empleado", con);
                DataTable dt = new DataTable();
                da.Fill(dt);
                dataGridView1.DataSource = dt;
            }
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            CargarDatos();
        }
    }
}
